## `sources/perfetto/BUILD`

This chunk is the latter part of Perfetto’s Bazel-style build definition, apparently generated from GN targets. It maps many Perfetto source groups, proto generation targets, Android SDK/JNI targets, and public binaries/libraries into `perfetto_*` build macros.

**Purpose and structure:**  
The file defines build targets for traced probes, tracing IPC/core/service layers, Android Java/JNI SDK pieces, proto libraries in several languages, protozero libraries, descriptor-generation targets, and public artifacts such as `perfetto`, `trace_processor`, `traceconv`, `traced`, and `traced_probes`.

**Important build symbols/configuration:**

- `perfetto_filegroup`: groups C++ source/header files by GN target.
- `perfetto_cc_library`, `perfetto_cc_binary`: main native library/binary targets.
- `perfetto_android_binary`, `perfetto_android_library`, `perfetto_android_jni_library`: Android SDK/app/test/JNI build targets.
- `perfetto_proto_library`: raw proto source-set targets.
- `perfetto_cc_proto_library`, `perfetto_cc_protocpp_library`, `perfetto_cc_protozero_library`: generated C++ proto/protozero variants.
- `perfetto_java_proto_library`, `perfetto_java_lite_proto_library`, `perfetto_py_proto_library`, `perfetto_dart_proto_library`, `perfetto_go_proto_library`, `perfetto_jspb_proto_library`: language-specific generated proto bindings.
- `perfetto_proto_descriptor`: descriptor-set generation targets with `.bin` outputs.
- `PERFETTO_CONFIG`: central configuration object used for visibility, public visibility, proto visibility, and external dependency lists such as SQLite, zlib, demangling, protobuf descriptor proto, Android test deps, and error-prone annotations.
- `build_config_hdr`: special default build config header target, intentionally not a regular `perfetto_cc_library` to avoid cycles.

**Native tracing/probe targets:**  
The chunk defines source groups for probe implementations:

- Filesystem probes: scanner, mount parsing, inode data source/cache, prefix/range helpers.
- Ftrace probes: atrace wrappers, CPU reader/stats parser, event metadata, config muxing, controller/data source, print filtering, tracefs access, predefined/vendor tracepoints.
- Other probe data sources: initial display state, journald, metatrace, packages list/parser, power, process stats, statsd binder client, sys stats, system info, user list.
- Shared probe infrastructure: `probes_data_source`, `probes_producer`, and `probes.cc`.

These integrate into public binaries through `traced_probes`, which depends on `:libperfetto` and adds `src/traced/probes/main.cc`.

**Tracing core/service/IPC targets:**  
The visible build groups cover:

- `src_tracing_core_core`: shared memory ABI/arbiter, trace writers, packet handling, ID allocation.
- IPC client/service groups for consumer, producer, relay, shared memory/memfd, default socket.
- `src_tracing_service_service`: tracing service internals including clocks, buffers v1/v2, packet validation, random, metatrace writer, service endpoints/sessions.
- `src_tracing_client_api_without_backends`: public/client tracing API implementation, muxer, track event internals, platform backends, fake backends, traced values, policies.

These targets feed into `libperfetto_client_experimental`, `perfetto`, and likely `libperfetto` outside the visible chunk.

**Android SDK/JNI integration:**  
The chunk defines two Android-facing SDK areas:

- `src_android_sdk_java_main_perfetto_trace_lib`: Java API files under `dev/perfetto/sdk`, depending on JNI target `src_android_sdk_jni_libperfetto_jni`.
- `src_android_sdk_jni_libperfetto_jni`: builds `libperfetto_jni.so`, links `-llog`, includes public ABI/base/protozero headers, and depends on `:libperfetto_c`.
- JNI source groups include generated-looking native entrypoints such as `dev_perfetto_sdk_PerfettoTrace.cc`.
- Native helper headers provide scoped JNI utility wrappers.
- A separate example Java SDK app builds `libperfetto_jni_wrapper_lib.so` from `src/java_sdk/main/cpp/*`, also linking `-llog` and depending on `:libperfetto_c`.

Instrumentation tests are declared for both SDK areas, with `testonly = True` on test app/lib targets.

**Proto graph:**  
A large part of the chunk builds Perfetto’s schema surface. There are aggregate public-ish targets:

- `config_proto`, plus C++/Java/Java lite/Python/Dart variants.
- `trace_proto`, plus generated variants.
- `winscope_proto`, metrics proto families, chromium proto, chrome metrics proto, trace processor proto, trace summary proto, proto filtering options.
- `trace_zero`: a large `perfetto_cc_library` exposing many protozero headers and depending on all corresponding protozero libraries plus `:protozero`.

The proto source sets cover common/config/trace/metrics/protovm/ipc/third-party namespaces. Descriptor outputs are generated for config, trace, trace processor-related schemas, metrics, track event, winscope, Android extensions, Chromium, GPU interned/track event, and trace summaries.

**Public/native artifacts:**  

- `libperfetto_client_experimental`: static public library bundling tracing client API, IPC, service, core tracing, proto filtering, Android stats, protozero/proto C++ dependencies, base utilities, and protovm.
- `perfetto`: public CLI binary using perfetto command sources, IPC consumer/producer/common code, config/trace proto deps, descriptor generators, and `src/perfetto_cmd/main.cc`.
- `trace_processor`: large static public library combining importers, storage, SQL engine/parser/tokenizer, plugins, metrics, trace summary, SQLite bindings, utility parsers/readers, generated descriptors, stdlib SQL, and external deps including SQLite, percentile extension, zlib, and demangling.
- `trace_processor_shell`: thin public binary around `trace_processor_shell_lib`.
- `traceconv`: public converter binary with trace processor stack plus trace conversion, pprof builder, symbolization/deobfuscation, enrichment, tar/zip/gzip utilities, and generated descriptors.
- `traced_probes`: public probes daemon binary.
- `traced`: public tracing service daemon binary.

**Dependencies and integration role:**  
This file is an integration hub. Most high-level targets assemble previously declared filegroups and generated proto targets rather than listing implementation files directly. The dependency model is explicit and label-heavy: public binaries depend on internal source-group labels, generated descriptors, protozero libraries, base/platform utilities, and external dependencies through `PERFETTO_CONFIG.deps`.

ABI/binary-tooling-relevant details include shared memory ABI files, IPC shared memory implementations, Windows/POSIX platform source groups, JNI `.so` binary names, Android `-llog` linkage, public ABI headers, descriptor `.bin` generation, and static-link flags on key libraries.

**Risks and maintenance notes:**

- The file is very large and mechanically structured; manual edits risk breaking generated GN-to-Bazel consistency.
- Proto dependency fan-out is substantial. Adding or moving a proto likely requires updating raw proto, generated language bindings, protozero targets, aggregate deps, and possibly descriptor targets.
- Public binaries duplicate large dependency lists, especially `trace_processor` and `traceconv`; inconsistent changes could create subtle build differences.
- Visibility is centralized through `PERFETTO_CONFIG`; changing visibility semantics can affect many language bindings at once.
- JNI targets have explicit binary names and Android linkopts; renames or missing `-llog` linkage would affect runtime loading.
- The chunk begins mid-target, so the first visible lines are incomplete context and should not be treated as a full target definition.

**Study notes:**  
Read this file as a build graph index rather than implementation logic. For source investigation, start from public targets (`perfetto`, `trace_processor`, `traceconv`, `traced`, `traced_probes`) and follow their `srcs` labels to filegroups. For schema work, distinguish raw proto targets from generated variants: `*_protos` are source sets, `*_cpp`/`*_cc_proto` are generated C++ protobuf bindings, and `*_zero` are protozero bindings used heavily by native tracing and trace processor code.
