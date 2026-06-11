## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This is an ABI corpus XML snapshot for `liblttng-ust-java.so.0` on `elf-amd-x86_64`. It appears generated from `src/lib/lttng-ust-java/LTTngUst.c` and related headers, and records exported ELF symbols, dynamic library dependencies, type layouts, JNI types, and LTTng UST tracepoint structures for ABI comparison.

Important exported functions are JNI entry points for `org.lttng.ust.LTTngUst`:

- `Java_org_lttng_ust_LTTngUst_tracepointInt(JNIEnv*, jobject, jstring, jint)`
- `Java_org_lttng_ust_LTTngUst_tracepointIntInt(JNIEnv*, jobject, jstring, jint, jint)`
- `Java_org_lttng_ust_LTTngUst_tracepointLong(JNIEnv*, jobject, jstring, jlong)`
- `Java_org_lttng_ust_LTTngUst_tracepointLongLong(JNIEnv*, jobject, jstring, jlong, jlong)`
- `Java_org_lttng_ust_LTTngUst_tracepointString(JNIEnv*, jobject, jstring, jstring)`

The visible ABI depends on `libc`, the dynamic loader, `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, `librt`, `libdl`, `libnuma`, and `libpthread`. This positions the library as a JNI bridge from Java into LTTng UST tracepoint emission.

Key ABI data includes LTTng tracepoint metadata structures such as `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_probe_desc`, `lttng_ust_event_desc`, `lttng_ust_tracepoint_class`, and `lttng_ust_event_field`. The snapshot also exposes generated tracepoint variables for provider `lttng_ust_java`, including tracepoints for int, int-int, long, long-long, and string events.

JNI integration is central: the file embeds the full `JNINativeInterface_` layout from the platform JDK headers, plus Java primitive typedefs such as `jint`, `jlong`, `jstring`, `jobject`, and `JNIEnv`. ABI stability therefore depends not only on LTTng headers but also on the JDK header ABI used to generate this corpus.

Risks and compatibility notes:

- Exported JNI symbol names are the Java/native contract; renaming Java package/class/methods or changing native signatures breaks loading or invocation.
- `jlong` is recorded as `long int` on this platform, 64 bits here; portability should be checked against other architecture ABI snapshots.
- Tracepoint structs include explicit layout offsets and sizes, so changes in LTTng public headers can produce ABI diffs even if Java-facing methods remain unchanged.
- The file is a partial chunk; later function-type definitions and the closing corpus are not visible, so this note only covers the exposed portion.

Study notes: treat this file as generated ABI evidence, not hand-authored source. The most useful review targets are exported symbol set, `elf-needed` dependencies, JNI function signatures, tracepoint provider variables, and struct layout changes across versions.
