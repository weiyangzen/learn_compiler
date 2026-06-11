## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-context-jni.so.0.xml`

**Purpose:** Partial ABI corpus XML for `liblttng-ust-context-jni.so.0` on `x86_64-pc-linux-gnu`. This chunk records function type signatures used by ABI tooling, likely for compatibility comparison.

**Important symbols/configuration:** Visible `function-type` entries define 64-bit function signatures:
- `type-id-538`: `void (JNIEnv*, jstring, jsize, jsize, char*)`
- `type-id-539`: `void (JNIEnv*, jstring, jsize, jsize, jchar*)`
- `type-id-540`: `void (JNIEnv*, jweak)`
- `type-id-541`: `void* (JNIEnv*, jarray, jboolean*)`
- `type-id-542`: `void* (JNIEnv*, jobject)`
- The preceding truncated entry returns `void` and includes `JNIEnv*`, `jstring`, and `const jchar*`.

**Dependencies:** The ABI depends on JNI type definitions referenced indirectly by `type-id-*`: `JNIEnv*`, `jstring`, `jsize`, `jchar*`, `jweak`, `jarray`, `jboolean*`, `jobject`, `char*`, and `void*`.

**Integration role:** This XML chunk contributes type information to the ABI corpus under `<abi-instr>`, ending the document with `</abi-instr>` and `</abi-corpus>`. ABI comparison tools can use these signatures to validate JNI-facing binary compatibility.

**Risks:** Type IDs are opaque in this chunk; correctness depends on matching definitions elsewhere in the same XML. Any mismatch in pointer constness, return type, or JNI typedef resolution would affect ABI compatibility checks.

**Study notes:** This is generated ABI metadata rather than hand-written source. Focus on signature stability: parameter order, pointer types, JNI typedefs, and return types are the meaningful elements visible here.
