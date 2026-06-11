## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-java.so.0` on `x86_64-pc-linux-gnu`. It records function type definitions, not executable logic. The visible portion is dominated by JNI-related function prototypes and closes the `<abi-instr>` and `<abi-corpus>` document.

Important symbols/configuration:

- `function-type` entries `type-id-537` through `type-id-580`.
- All visible function types have `size-in-bits='64'`, matching the x86_64 ABI model for function pointers.
- Common JNI dependency types referenced by ID:
  - `JNIEnv*`: `type-id-307`
  - `jclass`: `type-id-267`
  - `jobject`: `type-id-266`
  - `jmethodID`: `type-id-272`
  - `jfieldID`: `type-id-274`
  - `jsize`: `type-id-270`
  - scalar JNI typedefs such as `jint`, `jlong`, `jshort`, `jfloat`, `jdouble`, `jboolean`, `jbyte`, `jchar`
  - JNI array/string/object types such as `jintArray`, `jlongArray`, `jshortArray`, `jfloatArray`, `jdoubleArray`, `jobjectArray`, `jstring`, `jweak`
- Several call variants are represented:
  - variadic JNI calls, marked with `<parameter is-variadic='yes'/>`
  - `__va_list_tag*` variants
  - `const jvalue*` argument-array variants
- Array/string access signatures appear for primitive arrays and strings, including const input buffers and mutable output buffers.
- `type-id-580` defines a generic `void* (void*)` function type.

Dependencies and integration role:

- This file depends on a complete type graph elsewhere in the same XML document; the chunk only shows references like `type-id-307`, not their definitions.
- It is ABI/binary-tooling data, likely consumed by comparison or compatibility tooling rather than compiled directly.
- The visible signatures model part of the JNI interface surface used by the Java-facing shared object ABI.

Risks:

- Type IDs are positional/schema-linked; changing earlier definitions could alter the meaning of these references.
- Variadic JNI signatures are ABI-sensitive and harder for compatibility tools to reason about than fixed parameter lists.
- Pointer constness matters for compatibility: `const jvalue*`, `const jint*`, `jint*`, etc. are distinct ABI type records here.
- Because this is a partial chunk, exported symbol names and the mapping from these function types to concrete declarations are not visible.

Study notes:

- Treat this file as generated ABI metadata, not hand-authored source.
- For ABI review, compare function type IDs, parameter order, const qualifiers, variadic markers, and return types.
- The closing tags indicate this is the final segment of the ABI corpus.
