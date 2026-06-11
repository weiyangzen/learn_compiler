## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. The visible content consists entirely of `<function-type>` declarations inside `<abi-instr>`, ending with `</abi-corpus>`.

Important symbols are anonymous ABI type IDs `type-id-531` through `type-id-555`, plus references to earlier type IDs for JNI/JVM C API types: `JNIEnv*`, `jobject`, `jclass`, `jmethodID`, `jfieldID`, primitive JNI typedefs, arrays, strings, weak refs, `jvalue`, `__va_list_tag*`, and raw `void*`/`char*` pointers.

The function signatures model JNI function-table call shapes, including:
- instance/static method invocation forms with variadic, `va_list`, and `const jvalue*` arguments;
- object field setters for primitive/object values;
- short-array access/release and region transfer functions;
- string UTF/UTF-16 release and region-copy functions;
- weak/global reference cleanup shape;
- direct buffer or raw-pointer-returning helpers.

Dependencies visible here are ABI-level references to JNI type definitions and platform ABI types. The XML depends on prior definitions of all referenced `type-id-*` entries, which are not visible in this chunk.

Its integration role is ABI compatibility tracking: tooling can compare this XML against another corpus to detect binary-interface changes in the Java/JNI-facing UST shared library. Because this is generated ABI metadata, correctness depends on stable type IDs, target architecture, compiler/JDK headers, and ABI dumper behavior.

Risks/study notes:
- This is a partial view; no exported functions or type definitions are visible here, only function-type records.
- Variadic JNI signatures are ABI-sensitive and harder to compare semantically than fixed signatures.
- Pointer-heavy JNI APIs make constness and typedef expansion important for ABI diff tools.
- The final `</abi-corpus>` confirms this chunk closes the XML document.
