## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This is an ABI corpus XML for the x86_64 ELF shared object `liblttng-ust-log4j-jni.so.0`. The visible chunk describes exported ELF symbols, dynamic library dependencies, and a large set of C/JNI/LTTng type declarations extracted from `src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c`.

Important exported symbols are the two JNI entry points:

- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepoint`
- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepointWithContext`

Both are globally visible function symbols. The first accepts Java log event fields: message, logger name, class, method, file, line number, timestamp, log level, and thread name. The second extends that ABI with `jbyteArray context_info_entries` and `jbyteArray context_info_strings`, indicating native handling of additional log context payloads.

The shared object depends on LTTng UST and runtime libraries: `liblttng-ust-context-jni.so.0`, `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, plus `libc`, dynamic loader, `librt`, `libdl`, `libnuma`, and `libpthread`. This places the file in the ABI/binary compatibility surface between Java Log4j instrumentation and LTTng UST tracing.

Visible LTTng ABI-relevant structures include `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, `lttng_ust_tracepoint_destructors_syms`, `lttng_ust_probe_desc`, `lttng_ust_event_desc`, `lttng_ust_tracepoint_class`, `lttng_ust_event_field`, and `lttng_ust_type_common`. These encode tracepoint provider registration, event descriptors, field metadata, callback wiring, and runtime tracepoint state. The visible global variables include `lttng_ust_tracepoint_lttng_log4j___event`, `lttng_ust__probe_desc___lttng_log4j`, and `lttng_ust_tracepoint_provider_lttng_log4j`, tying the JNI entry points to the `lttng_log4j` tracepoint provider.

The XML also includes the full JNI interface table shape from `/usr/lib/jvm/default/include/jni.h`, including `JNINativeInterface_`, `JNIInvokeInterface_`, `JNIEnv`, `JavaVM`, `jobject`, `jstring`, primitive JNI typedefs, array typedefs, and many function pointer signatures. For ABI review, most of this is dependency type context rather than project-authored logic, but it is still relevant because the exported JNI functions’ signatures depend on these exact platform/JDK typedef layouts.

Risks are mostly ABI stability risks: changing JNI method names, parameter order, Java package/class naming, or `tracepointWithContext` array parameters would break Java native binding. Changing LTTng tracepoint structures, provider names, event descriptors, or exported symbol visibility would affect tracepoint discovery and binary compatibility. The ABI is also architecture- and toolchain-specific: this corpus is explicitly `elf-amd-x86_64`, 64-bit pointer sized, and generated against a specific JDK include layout.

Study notes: treat this file as generated ABI evidence, not implementation source. The most useful review anchors are the two exported JNI functions, their parameter lists, the `lttng_log4j` tracepoint globals, and the `elf-needed` dependency list. The chunk is partial, so avoid conclusions about function bodies or complete event field definitions beyond the declarations visible here.
