## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-log4j-jni.so.0.xml`

This is an ABI corpus XML for the x86_64 ELF shared object `liblttng-ust-log4j-jni.so.0`, generated from C99 source `liblttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c`. It records exported ELF symbols, type layouts, JNI signatures, and dependent shared libraries for binary compatibility checking.

Important exported functions are the JNI entry points:

- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepoint`
- `Java_org_lttng_ust_agent_log4j_LttngLog4jApi_tracepointWithContext`

Both return `void` and bridge Java Log4j data into native LTTng UST tracing. The basic `tracepoint` takes `JNIEnv*`, `jobject`, message/logger/class/method/file strings, line number, timestamp, log level, and thread name. The context variant adds two `jbyteArray` parameters: `context_info_entries` and `context_info_strings`.

Important exported variables are:

- `__tracepoint_lttng_log4j___event`, a `struct lttng_ust_tracepoint` object, size 56 bytes.
- `__tracepoint_provider_lttng_log4j`, an `int` provider reference, size 4 bytes.

The ABI includes key LTTng tracepoint structures from `include/lttng/tracepoint*.h`: `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`. These layouts are ABI-relevant because exported tracepoint globals embed or reference them. It also includes the full visible JNI surface from `/usr/lib/jvm/default/include/jni.h`, especially `JNINativeInterface_`, JNI primitive typedefs, object aliases, `jvalue`, `JNINativeMethod`, and `JavaVM` invoke interfaces.

Runtime dependencies recorded in `<elf-needed>` are `liblttng-ust-context-jni.so.0`, `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and the x86_64 dynamic loader. This places the library in the Java agent/JNI boundary while depending on LTTng UST, tracepoint registration, userspace RCU, NUMA, and libc threading/runtime support.

Integration role: this file is not implementation code; it is binary metadata for verifying that the Log4j JNI adapter’s exported ABI stays stable across builds or releases. The Java class `org.lttng.ust.agent.log4j.LttngLog4jApi` must match these native names and parameter signatures exactly for JNI resolution.

Risks and study notes: ABI drift in JNI function names, parameter order, or primitive widths would break Java/native linkage. Changes to exported tracepoint variable names or `lttng_ust_tracepoint` layout can affect tracing compatibility. The corpus is architecture- and toolchain-specific: it records `elf-amd-x86_64`, 64-bit pointer layouts, and JNI headers from `/usr/lib/jvm/default`, so comparisons across architectures or JDK header variants need care. This chunk ends mid-type-list, so only the visible declarations and function signatures should be treated as available evidence.
