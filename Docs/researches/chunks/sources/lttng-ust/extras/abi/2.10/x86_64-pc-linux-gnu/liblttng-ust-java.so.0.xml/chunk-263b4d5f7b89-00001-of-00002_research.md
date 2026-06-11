## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-java.so.0.xml`

This is an ABI corpus XML dump for `liblttng-ust-java.so.0` on `elf-amd-x86_64`. It records exported ELF symbols, dynamic library dependencies, source-level type information, and ABI-relevant declarations extracted from `liblttng-ust-java/LTTngUst.c` and related headers.

Purpose: preserve the public ABI surface of the LTTng UST Java bridge for compatibility checking. The library exposes JNI entry points used by `org.lttng.ust.LTTngUst` Java code to emit LTTng tracepoints.

Important exported function symbols:

- `Java_org_lttng_ust_LTTngUst_tracepointInt`
- `Java_org_lttng_ust_LTTngUst_tracepointIntInt`
- `Java_org_lttng_ust_LTTngUst_tracepointLong`
- `Java_org_lttng_ust_LTTngUst_tracepointLongLong`
- `Java_org_lttng_ust_LTTngUst_tracepointString`

These are JNI-native functions returning `void`. Each receives `JNIEnv*`, `jobject`, an event-name `jstring`, and one or two payload values depending on overload: `jint`, `jlong`, or `jstring`.

Important exported variable symbols:

- `__tracepoint_lttng_ust_java___int_event`
- `__tracepoint_lttng_ust_java___int_int_event`
- `__tracepoint_lttng_ust_java___long_event`
- `__tracepoint_lttng_ust_java___long_long_event`
- `__tracepoint_lttng_ust_java___string_event`
- `__tracepoint_provider_lttng_ust_java`
- weak `__tracepoints__disable_destructors`

The tracepoint objects are `lttng_ust_tracepoint` instances, each 56 bytes on this ABI. The provider reference is an exported `int`.

Dynamic dependencies:

- `libc.so.6`
- `ld-linux-x86-64.so.2`
- `liblttng-ust.so.0`
- `liblttng-ust-tracepoint.so.0`
- `librt.so.1`
- `libdl.so.2`
- `liburcu-bp.so.6`
- `liburcu-cds.so.6`
- `libpthread.so.0`

Key ABI types visible here include `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, the full JNI `JNINativeInterface_`, `JNIInvokeInterface_`, and JNI scalar/reference typedefs such as `jint`, `jlong`, `jstring`, `jobject`, and `JNIEnv`.

Integration role: this shared object bridges Java method calls into LTTng UST tracepoints. Java code loads the native library and calls the JNI symbols; the native side depends on LTTng UST tracepoint registration machinery and URCU libraries.

Risks and compatibility notes:

- JNI symbol names are ABI-sensitive; Java package/class/method renames would break linkage unless native registration changes.
- `jlong` maps to `long int` here, 64-bit on this platform; ABI differs on non-LP64 targets.
- The tracepoint struct layout and exported tracepoint variable sizes are part of the compatibility surface.
- The XML embeds build-environment paths such as `/usr/lib/jvm/default/include/jni.h`, which may affect reproducibility of ABI dumps.
- This is chunk 1 of 2, so later function-type declarations and closing corpus data are not visible here.
