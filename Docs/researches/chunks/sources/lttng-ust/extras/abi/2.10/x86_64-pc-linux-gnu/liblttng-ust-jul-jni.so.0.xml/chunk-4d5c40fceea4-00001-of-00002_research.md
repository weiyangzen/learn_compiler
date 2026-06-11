## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-jul-jni.so.0.xml`

**Purpose:** XML ABI corpus for `liblttng-ust-jul-jni.so.0` on `elf-amd-x86_64`. It records exported ELF symbols, shared-library dependencies, debug/source provenance, and C/JNI/LTTng UST type layouts for ABI comparison or compatibility tracking.

**Important symbols/configuration:**
- SONAME: `liblttng-ust-jul-jni.so.0`
- Architecture: `elf-amd-x86_64`, 64-bit address size.
- ABI source unit: `lttng_ust_jul.c`, compile dir `liblttng-ust-java-agent/jni/jul`, language `LANG_C99`.
- Exported JNI functions:
  - `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepoint`
  - `Java_org_lttng_ust_agent_jul_LttngJulApi_tracepointWithContext`
- Exported tracepoint variables:
  - `__tracepoint_lttng_jul___event`
  - `__tracepoint_provider_lttng_jul`
  - weak `__tracepoints__disable_destructors`

**Dependencies:**
- Direct ELF dependencies include LTTng UST libraries, JNI context support, libc/runtime loader, `librt`, `libdl`, userspace RCU, and pthread:
  - `liblttng-ust-context-jni.so.0`
  - `liblttng-ust.so.0`
  - `liblttng-ust-tracepoint.so.0`
  - `liburcu-bp.so.6`
  - `liburcu-cds.so.6`
  - `libpthread.so.0`
  - `libc.so.6`, `ld-linux-x86-64.so.2`, `librt.so.1`, `libdl.so.2`

**Integration role:** This ABI describes the native JNI bridge for the Java Util Logging agent. Java class `org.lttng.ust.agent.jul.LttngJulApi` calls the exported native methods, which accept JUL event fields such as message, logger name, class name, method name, timestamp, log level, thread id, and optional context byte arrays. The ABI also exposes the LTTng tracepoint provider objects used to register and emit JUL tracepoints.

**Visible ABI-relevant types:**
- LTTng tracepoint structs from `include/lttng/tracepoint*.h`, including `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`.
- Full JNI interface table `JNINativeInterface_` from `/usr/lib/jvm/default/include/jni.h`, including string, array, object, method, field, exception, and VM access callbacks.
- JNI primitive typedefs such as `jint`, `jlong`, `jbyte`, `jstring`, `jbyteArray`, `JNIEnv`, and `JavaVM`.

**Risks:**
- ABI compatibility depends on exact exported JNI symbol names; Java package/class/method renames would break native binding unless wrappers are preserved.
- The exported tracepoint variable names are part of the observable binary ABI for tracepoint discovery/registration.
- JNI string and byte-array handling is not visible in this chunk, but the signatures show native code must correctly acquire/release Java string and array resources.
- The ABI is tied to JDK header layout from `/usr/lib/jvm/default/include/jni.h`; generated ABI diffs may be noisy if rebuilt against different JDK headers.

**Study notes:**
- Treat this file as generated ABI metadata, not hand-authored implementation.
- The most important public ABI surface in this chunk is small: two JNI functions plus three global tracepoint-related variables.
- `tracepointWithContext` extends `tracepoint` by adding `jbyteArray context_info_entries` and `jbyteArray context_info_strings`.
- The visible chunk is partial and cuts off during function-type declarations, so implementation bodies and the full ABI corpus are not available here.
