## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. It defines `function-type` entries inside `<abi-instr>`, ending with `</abi-corpus>`, so this file is likely consumed by ABI comparison/tooling rather than compiled directly.

Important visible symbols are type records `type-id-530` through `type-id-551`. They model JNI-style function signatures, including:

- Field setters: `void (JNIEnv*, jobject, jfieldID, jbyte|jchar|jdouble|jfloat|jint|jlong|jobject|jshort)`
- Method invocation forms: `void (JNIEnv*, jobject, jmethodID, __va_list_tag*)`, `const jvalue*`, and variadic `...`
- Object array setter: `void (JNIEnv*, jobjectArray, jsize, jobject)`
- Short array accessors/setters using `jshortArray`, `jshort*`, `const jshort*`, `jsize`, and `jint`
- String release/range operations involving `jstring`, `const char*`, `const jchar*`, `char*`, and `jchar*`
- Weak reference deletion-like signature: `void (JNIEnv*, jweak)`
- Raw pointer returns: `void* (JNIEnv*, jarray, jboolean*)`, `void* (JNIEnv*, jobject)`, and `void* (void*)`

Dependencies are represented entirely through referenced type IDs. The chunk depends on earlier XML definitions for JNI typedefs such as `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, `jarray`, `jstring`, `jweak`, primitive JNI typedefs, pointer types, `__va_list_tag*`, and `void*`. Those definitions are not visible here, so their exact layouts cannot be assessed from this chunk alone.

Integration-wise, these records describe ABI-relevant callable shapes for Java/JNI interaction in the LTTng UST Java shared library. ABI tools can use the stable `type-id-*` graph to compare exported interfaces or internal function pointer table compatibility across versions/builds.

Risks and study notes:

- The variadic signature `type-id-539` is ABI-sensitive; calling convention mismatches are hard to detect at source level.
- Pointer-heavy JNI signatures make const-correctness and ownership important, especially string/array release functions.
- The XML is generated/structured data; manual edits would be risky unless made by the same ABI generation pipeline.
- Because this is only the final chunk, symbol names, exported function mappings, and referenced base type definitions are unavailable here.
