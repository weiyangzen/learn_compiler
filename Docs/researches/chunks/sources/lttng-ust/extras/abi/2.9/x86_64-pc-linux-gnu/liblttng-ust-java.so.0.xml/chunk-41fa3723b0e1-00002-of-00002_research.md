## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI corpus XML file for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. It defines `function-type` entries, not executable logic. The visible section models JNI-related C function signatures using internal `type-id-*` references, then closes `</abi-instr>` and `</abi-corpus>`.

Important symbols are `type-id-530` through `type-id-551`. They describe function pointer ABI shapes such as field setters, method calls, string/array accessors, weak-reference cleanup, and generic pointer callbacks. Examples include `void (JNIEnv*, jobject, jfieldID, jint)`, `void (JNIEnv*, jobject, jmethodID, ...)`, `void* (JNIEnv*, jarray, jboolean*)`, and `void* (void*)`.

Dependencies are entirely type-reference based. The chunk relies on earlier XML definitions for `JNIEnv*`, `jobject`, `jfieldID`, `jmethodID`, JNI primitive typedefs, array typedefs, pointer types, `__va_list_tag*`, `const jvalue*`, and `void`. Those definitions are not visible here, so their exact layouts cannot be confirmed from this chunk.

Integration role: this file is ABI/binary-tooling metadata, likely consumed by ABI comparison or compatibility tooling. The function-type records preserve callable interface shapes for Java/JNI-facing native library symbols or structs.

Risks and study notes: the variadic signature `type-id-539` and `__va_list_tag*` signature `type-id-537` are ABI-sensitive on x86_64. Any mismatch in JNI typedef sizes, pointer constness, or array/string accessor signatures would affect ABI comparison results. Since only cross-references are present here, validation requires resolving the earlier `type-id` declarations in the same XML.
