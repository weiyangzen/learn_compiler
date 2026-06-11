## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

This chunk is the closing portion of an ABI corpus XML file for `liblttng-ust-context-jni.so.0`, specifically ABI type metadata for JNI-related function signatures on `x86_64-pc-linux-gnu`.

Important visible symbols are `function-type` entries `type-id-538` through `type-id-542`, all with `size-in-bits='64'`. They describe JNI callback/function pointer signatures such as:

- `void (JNIEnv*, jstring, jsize, jsize, char*)`
- `void (JNIEnv*, jstring, jsize, jsize, jchar*)`
- `void (JNIEnv*, jweak)`
- `void* (JNIEnv*, jarray, jboolean*)`
- `void* (JNIEnv*, jobject)`

The type IDs reference previously declared ABI types not visible in this chunk, including `JNIEnv*`, `jstring`, `jsize`, `char*`, `jchar*`, `jweak`, `jarray`, `jboolean*`, `jobject`, `void`, and `void*`.

Dependencies are implicit through JNI type definitions and the ABI XML schema/container structure: this fragment depends on earlier `type-id-*` declarations for primitive, pointer, and typedef resolution. It also depends on consumers that understand `<abi-corpus>`, `<abi-instr>`, `<function-type>`, `<parameter>`, and `<return>` elements, likely ABI comparison or introspection tooling.

Its integration role is ABI documentation/baseline data rather than executable source. These function signatures help encode the exported or referenced binary interface shape of the JNI context library, allowing tools to compare ABI compatibility across builds or versions.

Risks in this visible section are mostly ABI drift and type-resolution fragility. If any referenced `type-id-*` changes meaning elsewhere in the XML, these function signatures would be interpreted differently. Since this is only the file tail, the actual symbol names, containing declarations, and complete type graph are unavailable here.

Study notes: this chunk is useful for recognizing JNI ABI surface patterns: most functions take `JNIEnv*` as the first parameter, then JNI object/string/array handles, optional size parameters, and output buffers. The XML ends cleanly with `</abi-instr>` and `</abi-corpus>`, indicating this is the final fragment of the ABI corpus.
