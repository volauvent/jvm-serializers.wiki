Original wiki https://github.com/eishay/jvm-serializers/wiki
This page is only to show the benchmarks with an old Avro version 1.8.2

<h3>Test Platform</h3>
<li>OS:Red Hat Enterprise Linux Workstation, 7.6 (Maipo)</li>
<li>JVM:Oracle Corporation 1.8.0_212</li>
<li>CPU:Intel(R) Xeon(R) Silver 4108 CPU @1.80GHz</li>
<li>Cores (incl HT):16</li>

<h3>Disclaimer</h3>

This test focusses on en/decoding of a cyclefree data structure, but the featureset of the libraries compared differs a lot:
<ul><li>some serializers support cycle detection/object sharing others just write non-cyclic tree structures</li>
<li>some include full metadata in serialized output, some don't</li>
<li>some are cross platform, some are language specific</li>
<li>some are text based, some are binary,</li>
<li>some support versioning forward/backward, both, some don't</li></ul>

(See "ToolBehavior":wiki/ToolBehavior)
Other test data will yield different results (e.g. adding a non ascii char to every string :-) ). However the results give a raw estimation of library performance.


<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:547,826,1166,1216,746,1075,1503,1037,1073,1164,1326,1393,2055,1236,1452,2170,1521,1268|1058,931,666,741,1332,1018,712,1259,1499,1570,1525,1519,1035,1872,1694,1000,1680,2073&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,3341&chxr=1,0,3341&chxt=y,x&chxl=0:|json-col%2Fjackson%2Fdatabind|json%2Ffastjson%2Fdatabind|thrift|cbor%2Fjackson%2Bafterburner%2Fdatabind|msgpack%2Fdatabind|thrift-compact|smile%2Fjackson%2Bafterburner%2Fdatabind|cbor-col%2Fjackson%2Fdatabind|protobuf%2Fjackson%2Bafterburner%2Fdatabind|smile-col%2Fjackson%2Fdatabind|kryo-auto-flat|avro-fastserde-generic|json-array%2Ffastjson%2Fdatabind|fst-flat-pre|protobuf|avro-fastserde-specific|kryo-registered-flat|protostuff'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:140,136,136,136,136,150,153,152,151,151,152,165,168,168,184,171,187,331|78,88,88,88,88,86,89,90,91,91,91,87,86,87,89,113,109,9&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,340&chxr=1,0,340&chxt=y,x&chxl=0:|xml%2Fexi-manual|json-col%2Fjackson%2Fdatabind|json-array%2Ffastjson%2Fdatabind|kryo-auto-flat|smile-col%2Fjackson%2Fdatabind|fst-flat-pre|cbor-col%2Fjackson%2Fdatabind|thrift-compact|protobuf%2Fjackson%2Fdatabind|protobuf%2Fjackson%2Bafterburner%2Fdatabind|protobuf|protostuff|msgpack%2Fdatabind|avro-generic|avro-specific|avro-fastserde-generic|avro-fastserde-specific|kryo-registered-flat'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protostuff                            160     547    1058    1605    242   153
kryo-registered-flat                  113     826     931    1757    218   140
avro-fastserde-specific               175    1166     665    1832    224   136
protobuf                              392    1216     741    1957    242   152
fst-flat-pre                          123     746    1332    2078    254   168
json-array/fastjson/databind          120    1075    1018    2093    284   171
avro-fastserde-generic                530    1503     712    2215    224   136
kryo-auto-flat                        115    1037    1259    2296    273   184
smile-col/jackson/databind            123    1073    1499    2572    255   168
protobuf/jackson+afterburner/databind    122    1164    1570    2734    242   151
cbor-col/jackson/databind             117    1326    1525    2851    252   165
smile/jackson+afterburner/databind    120    1393    1518    2912    355   259
thrift-compact                        136    2055    1035    3090    243   152
msgpack/databind                       97    1236    1872    3108    236   150
cbor/jackson+afterburner/databind     120    1452    1695    3146    398   251
thrift                                137    2170    1000    3170    352   201
json/fastjson/databind                114    1521    1680    3201    489   271
json-col/jackson/databind             122    1268    2072    3341    296   187
json/jackson+afterburner/databind     115    1565    1915    3480    488   271
smile/jackson/databind                122    1531    1953    3484    341   248
protobuf/jackson/databind             129    1507    2224    3730    242   151
cbor/jackson/databind                 136    1645    2328    3973    398   251
avro-specific                         172    2213    1789    4002    224   136
avro-generic                          529    2563    1505    4068    224   136
json/jackson/databind                 120    1751    2697    4449    488   271
json/jackson-jr/databind              120    2028    2470    4498    471   263
json/protostuff-runtime               116    2507    2782    5289    472   252
xml/jackson/databind                  114    3708    6815   10522    686   296
json/gson/databind                    120    5773    4811   10584    489   268
xml/xstream+c                         121    6082   14856   20938    490   253
json/javax-tree/glassfish            1542    9414   19024   28438    488   273
xml/exi-manual                        115   16215   14353   30568    340   331
java-built-in                         118    6545   31538   38083    892   520
json/protobuf                         407    9303   63202   72505    500   262
json/json-lib/databind                122   30269   91308  121576    488   273
</pre>



<h3>Full Object Graph Serializers</h3>
Contains serializer(-configurations)
<ul><li>supporting full object graph write/read. Object graph may contain cycles. If an Object is referenced twice, it will be so after deserialization.</li>
<li>nothing is known in advance, no class generation, no preregistering of classes. Everything is captured at runtime using e.g. reflection.</li>
<li>note this usually cannot be used cross language, however JSON/XML formats may enable cross language deserialization.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x274&chd=t:860,1049,2123,3219,3413,3106,3986,4818,8375,11345,6977,15267,9954|1058,1157,2496,1524,1864,2386,7282,8298,10433,12352,30578,26847,35314&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,45268&chxr=1,0,45268&chxt=y,x&chxl=0:|stephenerialization|json%2Fflexjson%2Fdatabind|java-built-in-serializer|jboss-marshalling-serial|jboss-serialization|jboss-marshalling-river|hessian|jboss-marshalling-river-ct|kryo-auto|kryo-registered|fst|protostuff-graph-runtime|protostuff-graph'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x274&chd=t:153,153,154,198,203,208,319,282,395,503,520,587,522|83,89,90,93,98,111,185,224,213,356,372,348,574&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,1096&chxr=1,0,1096&chxt=y,x&chxl=0:|stephenerialization|jboss-serialization|java-built-in-serializer|jboss-marshalling-serial|jboss-marshalling-river|json%2Fflexjson%2Fdatabind|hessian|fst|jboss-marshalling-river-ct|kryo-auto|protostuff-graph-runtime|protostuff-graph|kryo-registered'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protostuff-graph                      161     860    1059    1918    242   153
protostuff-graph-runtime              116    1049    1157    2206    244   154
fst                                   115    2123    2497    4619    319   208
kryo-registered                       119    3219    1525    4743    236   153
kryo-auto                             122    3413    1864    5277    291   198
jboss-marshalling-river-ct            117    3106    2387    5492    301   203
hessian                               116    3986    7282   11268    504   319
jboss-marshalling-river               121    4818    8298   13116    608   395
jboss-serialization                   121    8375   10433   18808    935   587
jboss-marshalling-serial              120   11345   12351   23697    859   503
java-built-in-serializer              120    6977   30579   37555    892   520
json/flexjson/databind                119   15267   26847   42114    506   282
stephenerialization                   112    9954   35313   45268   1096   522
</pre>



<h3>Cross Lang Binary Serializers</h3>
Contains serializer(-configurations)
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>schema is known in advance (pre registration, intermediate message description languages, class generation).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x254&chd=t:768,1166,1216,742,1503,2055,1236,2170,1645,2213,2563,3986|955,666,741,1297,712,1035,1872,1000,2328,1789,1505,7282&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,11268&chxr=1,0,11268&chxt=y,x&chxl=0:|hessian|avro-generic|avro-specific|cbor%2Fjackson%2Fdatabind|thrift|msgpack%2Fdatabind|thrift-compact|avro-fastserde-generic|protobuf%2Fprotostuff|protobuf|avro-fastserde-specific|protobuf%2Fprotostuff-runtime'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x254&chd=t:136,136,136,136,150,152,152,152,153,201,251,319|88,88,88,88,86,90,90,91,91,151,147,185&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,504&chxr=1,0,504&chxt=y,x&chxl=0:|hessian|cbor%2Fjackson%2Fdatabind|thrift|protobuf%2Fprotostuff-runtime|thrift-compact|protobuf%2Fprotostuff|protobuf|msgpack%2Fdatabind|avro-generic|avro-specific|avro-fastserde-generic|avro-fastserde-specific'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf/protostuff-runtime           116     768     955    1723    244   153
avro-fastserde-specific               175    1166     665    1832    224   136
protobuf                              392    1216     741    1957    242   152
protobuf/protostuff                   203     742    1297    2039    242   152
avro-fastserde-generic                530    1503     712    2215    224   136
thrift-compact                        136    2055    1035    3090    243   152
msgpack/databind                       97    1236    1872    3108    236   150
thrift                                137    2170    1000    3170    352   201
cbor/jackson/databind                 136    1645    2328    3973    398   251
avro-specific                         172    2213    1789    4002    224   136
avro-generic                          529    2563    1505    4068    224   136
hessian                               116    3986    7282   11268    504   319
</pre>



<h3>XML/JSon Serializers</h3>
<ul><li>text format based. Usually can be read by anybody. Frequently inline schema inside data.</li>
<li>Mixed regarding required preparation, object graph awareness (references).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x334&chd=t:1075,1073,1326,1521,1268,1751,2028,2507,3708,5773,6082,9414,16215,15267,9303,30269|1018,1499,1525,1680,2073,2698,2470,2782,6814,4811,14856,19024,14353,26847,63202,91307&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,121576&chxr=1,0,121576&chxt=y,x&chxl=0:|json%2Fjson-lib%2Fdatabind|json%2Fprotobuf|json%2Fflexjson%2Fdatabind|xml%2Fexi-manual|json%2Fjavax-tree%2Fglassfish|xml%2Fxstream%2Bc|json%2Fgson%2Fdatabind|xml%2Fjackson%2Fdatabind|json%2Fprotostuff-runtime|json%2Fjackson-jr%2Fdatabind|json%2Fjackson%2Fdatabind|json-col%2Fjackson%2Fdatabind|json%2Ffastjson%2Fdatabind|cbor-col%2Fjackson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|json-array%2Ffastjson%2Fdatabind'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x334&chd=t:165,168,171,187,331,263,252,271,273,273,271,268,253,262,282,296|87,87,113,109,9,208,220,217,215,215,218,221,237,238,224,390&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,686&chxr=1,0,686&chxt=y,x&chxl=0:|xml%2Fjackson%2Fdatabind|json%2Fflexjson%2Fdatabind|json%2Fprotobuf|xml%2Fxstream%2Bc|json%2Fgson%2Fdatabind|json%2Ffastjson%2Fdatabind|json%2Fjson-lib%2Fdatabind|json%2Fjavax-tree%2Fglassfish|json%2Fjackson%2Fdatabind|json%2Fprotostuff-runtime|json%2Fjackson-jr%2Fdatabind|xml%2Fexi-manual|json-col%2Fjackson%2Fdatabind|json-array%2Ffastjson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|cbor-col%2Fjackson%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
json-array/fastjson/databind          120    1075    1018    2093    284   171
smile-col/jackson/databind            123    1073    1499    2572    255   168
cbor-col/jackson/databind             117    1326    1525    2851    252   165
json/fastjson/databind                114    1521    1680    3201    489   271
json-col/jackson/databind             122    1268    2072    3341    296   187
json/jackson/databind                 120    1751    2697    4449    488   271
json/jackson-jr/databind              120    2028    2470    4498    471   263
json/protostuff-runtime               116    2507    2782    5289    472   252
xml/jackson/databind                  114    3708    6815   10522    686   296
json/gson/databind                    120    5773    4811   10584    489   268
xml/xstream+c                         121    6082   14856   20938    490   253
json/javax-tree/glassfish            1542    9414   19024   28438    488   273
xml/exi-manual                        115   16215   14353   30568    340   331
json/flexjson/databind                119   15267   26847   42114    506   282
json/protobuf                         407    9303   63202   72505    500   262
json/json-lib/databind                122   30269   91308  121576    488   273
</pre>



<h3>Manually optimized Serializers</h3>
all flavours of manually optimized serializers. Handcoded and hardwired to exactly the benchmark's message structures.
<ul><li>illustrates what's possible, at what level generic approaches can be optimized in case
</li></ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:521,598,756,1015,1146,1389,1061,1067,1242,1417,1438,1737,2100,1914,2485,2004,2672,3272|628,1011,902,732,640,420,818,1065,1262,1594,1777,1684,1481,1725,1202,2566,3607,4827&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,8099&chxr=1,0,8099&chxt=y,x&chxl=0:|xml%2Fwoodstox-manual|xml%2Faalto-manual|json%2Fprotostuff-manual|avro-generic-manual|json%2Fjackson%2Fmanual|avro-specific-manual|jboss-marshalling-river-ct-manual|msgpack%2Fmanual|cbor%2Fjackson%2Fmanual|smile%2Fjackson%2Fmanual|java-manual|wobly-compact|avro-fastserde-generic-manual|avro-fastserde-specific-manual|wobly|kryo-opt|protostuff-manual|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:136,136,136,136,136,136,143,150,153,155,151,171,252,271,290,245,242,262|77,79,88,88,88,88,85,86,89,99,107,121,92,77,90,144,210,209&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,471&chxr=1,0,471&chxt=y,x&chxl=0:|json%2Fjackson%2Fmanual|json%2Fprotostuff-manual|cbor%2Fjackson%2Fmanual|xml%2Ffastinfo-manual|xml%2Fxstream%2Bc-fastinfo|smile%2Fjackson%2Fmanual|jboss-marshalling-river-ct-manual|java-manual|wobly|protostuff-manual|msgpack%2Fmanual|wobly-compact|avro-generic-manual|avro-specific-manual|avro-fastserde-generic-manual|avro-fastserde-specific-manual|kryo-opt|kryo-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                           115     521     627    1149    213   136
protostuff-manual                     121     598    1010    1609    242   153
kryo-opt                              124     756     902    1658    215   136
wobly                                  90    1015     733    1747    254   155
avro-fastserde-specific-manual        177    1146     641    1786    224   136
avro-fastserde-generic-manual         544    1389     420    1809    224   136
wobly-compact                          90    1061     818    1879    228   143
java-manual                           150    1067    1065    2132    258   151
smile/jackson/manual                  127    1242    1262    2504    344   252
cbor/jackson/manual                   120    1417    1593    3011    389   245
msgpack/manual                        122    1438    1777    3215    236   150
jboss-marshalling-river-ct-manual     116    1737    1684    3421    292   171
avro-specific-manual                  174    2100    1480    3581    224   136
json/jackson/manual                   123    1914    1725    3639    471   262
avro-generic-manual                   529    2485    1202    3687    224   136
json/protostuff-manual                115    2004    2566    4570    452   242
xml/aalto-manual                      121    2672    3607    6279    656   314
xml/woodstox-manual                   120    3272    4827    8099    656   314
jboss-marshalling-river-manual        121    2390    5833    8222    484   245
json/gson/manual                      122    4244    4115    8359    471   262
json/json-smart/manual-tree           123    6273    4302   10575    498   274
json/gson/manual-tree                 120    6067    6558   12626    488   268
xml/fastinfo-manual                   119    7389    6482   13871    380   290
bson/mongodb/manual                   122    3402   10828   14231    498   286
xml/javolution/manual                 122    5130    9371   14501    507   273
xml/xstream+c-aalto                   159    4768   10288   15057    528   282
xml/xstream+c-fastinfo                114    7545    9504   17049    348   271
json/org.json/manual-tree             120    8415    9617   18031    488   268
json/json.simple/manual               120    8247   10599   18846    498   274
xml/xstream+c-woodstox                124    6822   15020   21842    528   282
json/svenson/databind                 121    5884   16781   22665    501   271
json/javax-stream/glassfish           172    9805   18758   28563    471   262
json/jsonij/manual-jpath              120   26078   12488   38566    484   261
json/argo/manual-tree                 131   90276   18014  108290    488   273
</pre>



<h3>Cost of features</h3>
shows performance vs convenience of manually-selected libs.
<ul><li>cycle free, schema known at compile time, manual optimization: kryo-manual, msgpack/manual</li>
<li>cycle free, schema known at compile time: protostuff, fst-flat-pre, kryo-flat-pre. (note: protostuff uses class generation while the other two just require a list of classes to be written)</li>
<li>cycle free, schema UNKNOWN at compile time: fst-flat, kryo-flat, protostuff-runtime, msgpack/databind</li>
<li>full object graph awareness, schema UNKNOWN at compile time: fst, kryo.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:521,547,746,967,1236,1168,1438,2123|628,1058,1332,1230,1872,1984,1777,2496&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,4619&chxr=1,0,4619&chxt=y,x&chxl=0:|fst|msgpack%2Fmanual|fst-flat|msgpack%2Fdatabind|protostuff-runtime|fst-flat-pre|protostuff|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:136,150,150,153,154,168,207,208|77,86,86,89,90,86,110,111&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,319&chxr=1,0,319&chxt=y,x&chxl=0:|fst|fst-flat|fst-flat-pre|protostuff-runtime|protostuff|msgpack%2Fmanual|msgpack%2Fdatabind|kryo-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                           115     521     627    1149    213   136
protostuff                            160     547    1058    1605    242   153
fst-flat-pre                          123     746    1332    2078    254   168
protostuff-runtime                    124     967    1229    2197    244   154
msgpack/databind                       97    1236    1872    3108    236   150
fst-flat                              121    1168    1985    3152    317   207
msgpack/manual                        122    1438    1777    3215    236   150
fst                                   115    2123    2497    4619    319   208
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                           115     521     627    1149    213   136
protostuff                            160     547    1058    1605    242   153
protostuff-manual                     121     598    1010    1609    242   153
kryo-opt                              124     756     902    1658    215   136
protobuf/protostuff-runtime           116     768     955    1723    244   153
wobly                                  90    1015     733    1747    254   155
kryo-registered-flat                  113     826     931    1757    218   140
avro-fastserde-specific-manual        177    1146     641    1786    224   136
avro-fastserde-generic-manual         544    1389     420    1809    224   136
avro-fastserde-specific               175    1166     665    1832    224   136
wobly-compact                          90    1061     818    1879    228   143
protostuff-graph                      161     860    1059    1918    242   153
protobuf                              392    1216     741    1957    242   152
protobuf/protostuff                   203     742    1297    2039    242   152
fst-flat-pre                          123     746    1332    2078    254   168
json-array/fastjson/databind          120    1075    1018    2093    284   171
java-manual                           150    1067    1065    2132    258   151
protostuff-runtime                    124     967    1229    2197    244   154
protostuff-graph-runtime              116    1049    1157    2206    244   154
avro-fastserde-generic                530    1503     712    2215    224   136
kryo-auto-flat                        115    1037    1259    2296    273   184
smile/jackson/manual                  127    1242    1262    2504    344   252
smile-col/jackson/databind            123    1073    1499    2572    255   168
protobuf/jackson+afterburner/databind    122    1164    1570    2734    242   151
cbor-col/jackson/databind             117    1326    1525    2851    252   165
smile/jackson+afterburner/databind    120    1393    1518    2912    355   259
cbor/jackson/manual                   120    1417    1593    3011    389   245
thrift-compact                        136    2055    1035    3090    243   152
msgpack/databind                       97    1236    1872    3108    236   150
cbor/jackson+afterburner/databind     120    1452    1695    3146    398   251
fst-flat                              121    1168    1985    3152    317   207
thrift                                137    2170    1000    3170    352   201
json/fastjson/databind                114    1521    1680    3201    489   271
msgpack/manual                        122    1438    1777    3215    236   150
json-col/jackson/databind             122    1268    2072    3341    296   187
jboss-marshalling-river-ct-manual     116    1737    1684    3421    292   171
json/jackson+afterburner/databind     115    1565    1915    3480    488   271
smile/jackson/databind                122    1531    1953    3484    341   248
avro-specific-manual                  174    2100    1480    3581    224   136
json/jackson/manual                   123    1914    1725    3639    471   262
avro-generic-manual                   529    2485    1202    3687    224   136
protobuf/jackson/databind             129    1507    2224    3730    242   151
cbor/jackson/databind                 136    1645    2328    3973    398   251
avro-specific                         172    2213    1789    4002    224   136
avro-generic                          529    2563    1505    4068    224   136
json/jackson/databind                 120    1751    2697    4449    488   271
json/jackson-jr/databind              120    2028    2470    4498    471   263
json/protostuff-manual                115    2004    2566    4570    452   242
fst                                   115    2123    2497    4619    319   208
kryo-registered                       119    3219    1525    4743    236   153
kryo-auto                             122    3413    1864    5277    291   198
json/protostuff-runtime               116    2507    2782    5289    472   252
jboss-marshalling-river-ct            117    3106    2387    5492    301   203
xml/aalto-manual                      121    2672    3607    6279    656   314
xml/woodstox-manual                   120    3272    4827    8099    656   314
jboss-marshalling-river-manual        121    2390    5833    8222    484   245
json/gson/manual                      122    4244    4115    8359    471   262
xml/jackson/databind                  114    3708    6815   10522    686   296
json/json-smart/manual-tree           123    6273    4302   10575    498   274
json/gson/databind                    120    5773    4811   10584    489   268
hessian                               116    3986    7282   11268    504   319
json/gson/manual-tree                 120    6067    6558   12626    488   268
jboss-marshalling-river               121    4818    8298   13116    608   395
xml/fastinfo-manual                   119    7389    6482   13871    380   290
bson/mongodb/manual                   122    3402   10828   14231    498   286
xml/javolution/manual                 122    5130    9371   14501    507   273
xml/xstream+c-aalto                   159    4768   10288   15057    528   282
xml/xstream+c-fastinfo                114    7545    9504   17049    348   271
json/org.json/manual-tree             120    8415    9617   18031    488   268
jboss-serialization                   121    8375   10433   18808    935   587
json/json.simple/manual               120    8247   10599   18846    498   274
xml/xstream+c                         121    6082   14856   20938    490   253
xml/xstream+c-woodstox                124    6822   15020   21842    528   282
json/svenson/databind                 121    5884   16781   22665    501   271
jboss-marshalling-serial              120   11345   12351   23697    859   503
json/javax-tree/glassfish            1542    9414   19024   28438    488   273
json/javax-stream/glassfish           172    9805   18758   28563    471   262
xml/exi-manual                        115   16215   14353   30568    340   331
java-built-in-serializer              120    6977   30579   37555    892   520
java-built-in                         118    6545   31538   38083    892   520
json/jsonij/manual-jpath              120   26078   12488   38566    484   261
json/flexjson/databind                119   15267   26847   42114    506   282
stephenerialization                   112    9954   35313   45268   1096   522
json/protobuf                         407    9303   63202   72505    500   262
json/argo/manual-tree                 131   90276   18014  108290    488   273
json/json-lib/databind                122   30269   91308  121576    488   273
</pre>



<pre>                                   Effort          Format         Structure  Misc
kryo-manual                        MANUAL_OPT      BINARY         FLAT_TREE  [] complete manual optimization                             
protostuff                         CLASSES_KNOWN   BINARY         FLAT_TREE  [] generated code                                           
protostuff-manual                  MANUAL_OPT      BINARY         FLAT_TREE  [] manual                                                   
kryo-opt                           MANUAL_OPT      BINARY         FLAT_TREE  [] manual optimization                                      
protobuf/protostuff-runtime        ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  [] protobuf + reflection                                    
wobly                              MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
kryo-registered-flat               CLASSES_KNOWN   BINARY         FLAT_TREE  [] class registration, no references (typical usage)        
avro-fastserde-specific-manual     MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
avro-fastserde-generic-manual      MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
avro-fastserde-specific            CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
wobly-compact                      MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
protostuff-graph                   CLASSES_KNOWN   BINARY         FULL_GRAPH [] graph + generated code                                   
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
protobuf/protostuff                CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] protobuf + generated code                                
fst-flat-pre                       CLASSES_KNOWN   BINARY         FLAT_TREE  [] fst in unshared mode with preregistered classes          
json-array/fastjson/databind       ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
java-manual                        MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
protostuff-runtime                 ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] reflection                                               
protostuff-graph-runtime           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] graph + reflection                                       
avro-fastserde-generic             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
kryo-auto-flat                     ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] no class registration, no references                     
smile/jackson/manual               MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
smile-col/jackson/databind         ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
protobuf/jackson+afterburner/databind CLASSES_KNOWN   BINARY         FLAT_TREE  []                                                          
cbor-col/jackson/databind          ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
smile/jackson+afterburner/databind ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
cbor/jackson/manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
msgpack/databind                   CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
cbor/jackson+afterburner/databind  ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
fst-flat                           ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] fst default, but unshared mode                           
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
json/fastjson/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
msgpack/manual                     MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
json-col/jackson/databind          ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
jboss-marshalling-river-ct-manual  MANUAL_OPT      BINARY         FULL_GRAPH [] full graph preregistered classes, manual optimization    
json/jackson+afterburner/databind  ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
smile/jackson/databind             ZERO_KNOWLEDGE  BINARY         FLAT_TREE  []                                                          
avro-specific-manual               MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
json/jackson/manual                MANUAL_OPT      JSON           FLAT_TREE  []                                                          
avro-generic-manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
protobuf/jackson/databind          CLASSES_KNOWN   BINARY         FLAT_TREE  []                                                          
cbor/jackson/databind              ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  []                                                          
avro-specific                      CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
avro-generic                       CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [VERSIONING_BACKWARD_COMPATIBLE, VERSIONING_FORWARD_COMPATIBLE, VERSIONING_MISMATCH_DETECTION] 
json/jackson/databind              ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/jackson-jr/databind           ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/protostuff-manual             MANUAL_OPT      JSON           FLAT_TREE  [] json + manual                                            
fst                                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] default: JDK serialization drop-in-replacement mode      
kryo-registered                    CLASSES_KNOWN   BINARY         FULL_GRAPH [] class registration, references (typical usage)           
kryo-auto                          ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] no class registration, references                        
json/protostuff-runtime            ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] json + reflection                                        
jboss-marshalling-river-ct         CLASSES_KNOWN   BINARY         FULL_GRAPH [] full graph with preregistered classes                    
xml/aalto-manual                   MANUAL_OPT      XML            UNKNOWN    []                                                          
xml/woodstox-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
jboss-marshalling-river-manual     MANUAL_OPT      BINARY         FULL_GRAPH [] full graph with manual optimizations                     
json/gson/manual                   MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/jackson/databind               ZERO_KNOWLEDGE  XML            FLAT_TREE  []                                                          
json/json-smart/manual-tree        MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/gson/databind                 ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
hessian                            ZERO_KNOWLEDGE  BIN_CROSSLANG  FULL_GRAPH []                                                          
json/gson/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
jboss-marshalling-river            ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] full graph zero knowledge                                
xml/fastinfo-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
bson/mongodb/manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
xml/javolution/manual              MANUAL_OPT      XML            FLAT_TREE  []                                                          
xml/xstream+c-aalto                MANUAL_OPT      XML            FLAT_TREE  []                                                          
xml/xstream+c-fastinfo             MANUAL_OPT      XML            FLAT_TREE  []                                                          
json/org.json/manual-tree          MANUAL_OPT      JSON           FLAT_TREE  []                                                          
jboss-serialization                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
json/json.simple/manual            MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/xstream+c                      ZERO_KNOWLEDGE  XML            FLAT_TREE  []                                                          
xml/xstream+c-woodstox             MANUAL_OPT      XML            FLAT_TREE  []                                                          
json/svenson/databind              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
jboss-marshalling-serial           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
json/javax-tree/glassfish          ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/javax-stream/glassfish        MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/exi-manual                     ZERO_KNOWLEDGE  XML            UNKNOWN    []                                                          
java-built-in-serializer           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
java-built-in                      ZERO_KNOWLEDGE  BINARY         FLAT_TREE  []                                                          
json/jsonij/manual-jpath           MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/flexjson/databind             ZERO_KNOWLEDGE  JSON           FULL_GRAPH []                                                          
stephenerialization                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] null                                                     
json/protobuf                      CLASSES_KNOWN   JSON           FLAT_TREE  []                                                          
json/argo/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json-lib/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
</pre>

