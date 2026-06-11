# Research: sources/binutils-gdb/gprofng/libcollector/jprofile.c

Source group: `group-000461-13243264c652`
Grouped report: `Docs/researches/groups/group-000461-13243264c652_research.md`

## `sources/binutils-gdb/gprofng/libcollector/jprofile.c`
- Purpose: Java/JVMTI profiling module for gprofng. It registers a collector module, attaches to an existing JVM or loads as an agent, records Java class/method metadata, dynamic code, GC/synchronization events, and exposes Java stack unwinding through `AsyncGetCallTrace`.
- Important symbols/configuration:
  - Entire feature is gated by `#if defined(GPROFNG_JAVA_PROFILING)`.
  - `module_interface` uses description `"*" SP_JCLASSES_FILE`, suggesting special handling/exemption from normal limits.
  - Global mode flags: `__collector_java_mode`, `__collector_java_asyncgetcalltrace_loaded`, `java_gc_on`, `java_mem_mode`, `java_sync_mode`, `is_hotspot_vm`.
  - `open_experiment()` enables Java profiling only if params contain `j:`; optional `H:` enables heap-related mode lookup, sync tracing is enabled later by `__collector_jprofile_enable_synctrace()`.
  - JVMTI callback table wires VM lifecycle, class load/prepare, compiled method load/unload, dynamic code generation, monitor contention, and GC events.
  - `__collector_ext_jstack_unwind()` bridges native sampling to Java frames using `AsyncGetCallTrace`, serializing `Java_info` + `JVMPI_CallFrame[]`.
- Dependencies:
  - JNI/JVMTI headers and ABI (`jni.h`, `jvmti.h`, `JavaVM`, `JNIEnv`, `jvmtiEnv`, `jmethodID`, JVMTI event APIs).
  - Collector internals for packet writing, dynamic function load/unload registration, logging, mutex/TSD, sampling/pause/resume/terminate.
  - Dynamic loader for `JNI_GetCreatedJavaVMs`, `AsyncGetCallTrace`, and optional sync/heap hooks from other modules.
- Integration role:
  - Supplies Java metadata records (`ARCH_JCLASS`, `ARCH_JMETHOD`, `ARCH_JCLASS_LOCATION`) and dynamic code load/unload events into collector archives.
  - Enables mixed native/Java stack profiling by discovering `AsyncGetCallTrace`.
  - Supports both startup agent load (`JVM_OnLoad`/`Agent_OnLoad`) and late attach (`__collector_jprofile_start_attach`).
  - Constructor `init_module()` self-registers with the collector at library load time.
- Risks:
  - `close_experiment()` explicitly says “fixme”; cleanup is partial/reset-based rather than a full JVMTI teardown.
  - `get_jvm_settings()` intentionally skips detailed JNI exception checking; comments acknowledge JVM fragility here.
  - `jvmti_ClassLoad()` obtains `GetStringUTFChars` for `resourceName` but no matching release is visible in this snippet.
  - `addToDynamicArchive()` mirrors dynamic class bytes into experiment storage; path handling is careful but any unexpected loader/name patterns affect archive layout.
  - Async stack unwinding depends on implementation-specific `AsyncGetCallTrace`; failure disables Java mode and logs `COL_ERROR_JVMNOJSTACK`.
  - HotSpot-specific parsing of `compile_info` is conditional but still relies on internal layout assumptions from JDK-era headers/comments.
- Study notes:
  - Separate the module into four concerns: experiment gating, JVMTI lifecycle/event plumbing, metadata serialization, and async Java stack unwinding.
  - The attach path is especially important: it retrofits profiling into an already-running JVM by calling `Agent_OnLoad`, then synthesizing VM init/codegen events.
