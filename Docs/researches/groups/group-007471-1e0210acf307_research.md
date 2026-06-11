## `sources/perfetto/protos/perfetto/config/android/android_sdk_sysprop_guard_config.proto`
Defines `AndroidSdkSyspropGuardConfig` for the `android.sdk_sysprop_guard` data source. Key fields are `surfaceflinger_skia_track_events`, `hwui_skia_track_events`, and `hwui_package_name_filter`; comments document concrete system property names and the non-reversible runtime effect until process restart. Integration role is as a control-plane toggle for routing Skia tracing to Perfetto `track_event` rather than ATrace, but it explicitly does not collect events itself. Main risk is broad blast radius: omitting `hwui_package_name_filter` makes HWUI changes global, and users must also enable `track_event` for actual trace visibility.

## `sources/perfetto/protos/perfetto/config/android/android_system_property_config.proto`
Defines `AndroidSystemPropertyConfig` for a polling data source over Android system properties. Important fields are `poll_ms` and repeated `property_name`, with an inline contract that names must start with `debug.tracing.` and polling should stay above 100 ms. Integration is straightforward: a lightweight config message consumed by `DataSourceConfig.android_system_property_config`. Risk is mostly misconfiguration: unsupported property namespaces or overly aggressive polling.

## `sources/perfetto/protos/perfetto/config/android/app_wakelock_config.proto`
Defines `AppWakelocksConfig` for `android.app_wakelocks`. Core knobs are `write_delay_ms` for batching/trace size tradeoff, `filter_duration_below_ms` for dropping short wakelocks, and `drop_owner_pid` for reducing interning cardinality. Integration role is trace volume shaping rather than source enablement semantics. Risks are lossy output if filtering is too high or if `drop_owner_pid` removes needed attribution; comments also note threshold should stay below the trace flush period.

## `sources/perfetto/protos/perfetto/config/android/cpu_per_uid_config.proto`
Very small config message `CpuPerUidConfig` for `android.cpu_per_uid`. Only field is `poll_ms`, so behavior is entirely controlled by sampling frequency. Integration is minimal through `DataSourceConfig.cpu_per_uid_config`. Study note: schema surface is intentionally narrow, implying most behavior lives in producer defaults.

## `sources/perfetto/protos/perfetto/config/android/inputmethod_config.proto`
Defines `InputMethodConfig` for `android.inputmethod` with three boolean switches: `client`, `service`, and `manager_service`. Purpose is selective tracing enablement across client-side IME usage, `InputMethodService`, and `InputMethodManagerService`. Integration role is feature scoping across Android IME subsystems. Risk is partial traces if only one tier is enabled.

## `sources/perfetto/protos/perfetto/config/android/kernel_wakelocks_config.proto`
Defines `KernelWakelocksConfig` for `android.kernel_wakelocks`. Single `poll_ms` field controls sampling frequency of kernel/native wakelock state. Integration is direct via `DataSourceConfig.kernel_wakelocks_config`. Study note: unlike `AppWakelocksConfig`, this schema exposes no filtering/compression knobs.

## `sources/perfetto/protos/perfetto/config/android/network_trace_config.proto`
Defines `NetworkPacketTraceConfig` for `android.network_packets`. Important fields are `poll_ms`, `aggregation_threshold`, `intern_limit`, and drop flags for `local_port`, `remote_port`, and `tcp_flags`; comments explain the per-packet vs aggregate transition and interning fallback behavior. Integration role is balancing fidelity, normalization quality, and ring-buffer pressure for packet tracing. Risks are trace loss from undersized polling, loss of diagnostics from dropped fields, and ambiguity from aggregate-only recording at low thresholds.

## `sources/perfetto/protos/perfetto/config/android/packages_list_config.proto`
Defines `PackagesListConfig` for `android.packages_list`. Core configuration includes exact-match `package_name_filter`, full-match `package_name_regex_filter`, and `only_write_on_cpu_use_every_ms` to switch from startup dump to activity-driven emission. Integration role is package metadata capture, optionally narrowed to packages seen using CPU. Risks are under-reporting due to filter mismatch or CPU-use gating; comments explicitly note regex support only from a newer Perfetto/Android version.

## `sources/perfetto/protos/perfetto/config/android/pixel_modem_config.proto`
Defines `PixelModemConfig` for `android.pixel.modem`. Key symbols are `EventGroup` (`LOW_BANDWIDTH`, `HIGH_AND_LOW_BANDWIDTH`) plus `pigweed_hash_allow_list` and `pigweed_hash_deny_list`; comments state allowlist wins over denylist. Integration role is modem-event selection and narrowing by hash identifiers. Risk is silent over-filtering if hash lists are wrong or stale.

## `sources/perfetto/protos/perfetto/config/android/protolog_config.proto`
Defines `ProtoLogConfig` and nested `ProtoLogGroup` for `android.protolog`, importing `protolog_common.proto` for `ProtoLogLevel`. Key controls are `tracing_mode`, repeated `group_overrides`, and `default_log_from_level`; per-group overrides can also enable `collect_stacktrace`. Integration role is fine-grained capture policy for ProtoLog streams. Risks are higher overhead and trace volume when stack traces are enabled or `ENABLE_ALL` is used.

## `sources/perfetto/protos/perfetto/config/android/surfaceflinger_layers_config.proto`
Defines `SurfaceFlingerLayersConfig` for `android.surfaceflinger.layers`. Important symbols are `Mode` (`ACTIVE`, `GENERATED`, `DUMP`, bugreport-only, `PROTOVM`) and repeated `TraceFlag` values for input/composition/etc. Integration role is selecting whether layers snapshots are live, generated from ring-buffered transactions, dump-only, or ProtoVM-derived. Risk comes from mode-dependent timing semantics: flush-triggered generation and bugreport-only behavior are materially different from active tracing.

## `sources/perfetto/protos/perfetto/config/android/surfaceflinger_transactions_config.proto`
Defines `SurfaceFlingerTransactionsConfig` for `android.surfaceflinger.transactions`. Only configuration is `Mode`, switching between `MODE_CONTINUOUS` ring-buffer flushes and `MODE_ACTIVE` live transaction recording. Integration role is choosing between lower-overhead buffered history and full active stream capture. Risk is missing intermediate transactions in continuous mode if buffer history is insufficient.

## `sources/perfetto/protos/perfetto/config/android/user_list_config.proto`
Defines `AndroidUserListConfig` for `android.user_list`. Repeated `user_type_filter` is an allowlist controlling which exact Android user-type strings remain visible; all others are normalized to `android.os.usertype.FILTERED`. Integration role is privacy/granularity control for user metadata emission. Risk is reduced analytical value if expected user types are omitted, and there is no regex support.

## `sources/perfetto/protos/perfetto/config/android/windowmanager_config.proto`
Defines `WindowManagerConfig` for `android.windowmanager`. Key enums are `LogFrequency`, `LogLevel`, and `LogMode`, controlling when snapshots happen, how much detail is emitted, and whether subsequent packets are full dumps or incremental patches. Integration role is tuning the fidelity/overhead tradeoff for window hierarchy traces. Risks are either high overhead (`VERBOSE`, `FULL_STATE`) or incomplete context if incremental mode is consumed without the initial full state.

## `sources/perfetto/protos/perfetto/config/chrome/BUILD.gn`
GN target template for generating a scenario-specific proto library named `scenario_@TYPE@`. It imports Perfetto GN helpers, depends on `..:@TYPE@`, compiles `scenario_config.proto`, and emits a descriptor file `scenario_config.descriptor` rooted at that proto. Integration role is binary-tooling/build plumbing for Chrome scenario configs, with Chromium-specific `generator_visibility` widening when `build_with_chromium` is set. Risk is template misuse if `@TYPE@` substitution or dependency wiring is wrong.

## `sources/perfetto/protos/perfetto/config/chrome/chrome_config.proto`
Defines `ChromeConfig`, the notable exception in this tree that is intended to generate a normal C++ class rather than lazy opaque bytes. Important fields are raw `trace_config`, privacy toggles, `convert_to_legacy_json`, `ClientPriority`, `json_agent_label_filter`, and `event_package_name_filter_enabled`. Integration role is configuring the Chrome-side tracing bridge, including legacy JSON output and privacy-sensitive field suppression. Risks include larger compatibility surface because this proto bypasses the generic lazy-config path.

## `sources/perfetto/protos/perfetto/config/chrome/histogram_samples.proto`
Defines `ChromiumHistogramSamplesConfig` with nested `HistogramSample`. It records histogram emissions filtered by `histogram_name` and value range bounds, plus `filter_histogram_names` for redaction. Integration role is targeted capture for `org.chromium.histogram_samples`. Risk is privacy/diagnostic tradeoff: filtering names improves privacy but weakens interpretability.

## `sources/perfetto/protos/perfetto/config/chrome/scenario_config.proto`
Defines the Chrome field-tracing scenario DSL: `TriggerRule`, `NestedScenarioConfig`, `ScenarioConfig`, `ChromeFieldTracingConfig`, and `TracingTriggerRulesConfig`, importing `trace_config.proto`. Important symbols include trigger `oneof` variants (`manual_trigger_name`, histogram, repeating interval), rule timing fields (`delay_ms`, `activation_delay_ms`), scenario lifecycle rule sets (`start_rules`, `stop_rules`, `upload_rules`, `setup_rules`), `nested_scenarios`, `trace_config`, and `use_system_backend`. Integration role is high-level orchestration of tracing enrollment, activation windows, uploads, and nested journeys. Risks are semantic complexity and state interactions: overlapping rules, delayed activation, and nested scenario transitions can be easy to misconfigure.

## `sources/perfetto/protos/perfetto/config/chrome/system_metrics.proto`
Defines `ChromiumSystemMetricsConfig` with a single `sampling_interval_ms`. Purpose is sampling counters for `org.chromium.system_metrics`. Integration is simple through `DataSourceConfig.chromium_system_metrics`. Study note: minimal schema suggests metric selection is fixed or descriptor-driven elsewhere.

## `sources/perfetto/protos/perfetto/config/chrome/v8_config.proto`
Defines `V8Config` for `code.v8.dev`. Two booleans, `log_script_sources` and `log_instructions`, control whether trace output includes JS source content and generated code. Integration role is deep VM/JIT introspection. Main risk is explicitly documented trace size explosion and higher sensitivity of captured content.

## `sources/perfetto/protos/perfetto/config/data_source_config.proto`
Central aggregation schema `DataSourceConfig` that binds generic session/runtime fields to many source-specific config protos. Important generic symbols include `name`, `target_buffer`/`target_buffer_name`, service-overwritten fields like `trace_duration_ms`, `stop_timeout_ms`, `session_initiator`, `tracing_session_id`, `buffer_exhausted_policy`, `priority_boost`, `protovm_config`, and fallback `legacy_config`; almost all source-specific fields are marked `[lazy = true]` to avoid pulling those types into tracing core. Integration role is the ABI/config junction between trace consumer, service, and producers, with explicit comments on field semantics, compatibility, and special cases like `chrome_config` and interceptor rerouting. Risks are high because this is protocol surface area: field IDs matter, some fields are consumer-write-forbidden, `target_buffer` has overloaded semantics, and new data sources must preserve lazy/non-lazy conventions.

## `sources/perfetto/protos/perfetto/config/etw/etw_config.proto`
Defines `EtwConfig` for `windows.etw`, modeled after Windows `EVENT_TRACE_PROPERTIES`. Key symbols are `KernelFlag` and repeated provider-event string lists for scheduler, memory, file, stack sampling, and disk. Integration role is mapping Perfetto tracing requests onto ETW kernel/provider selections. Risks include provider-string correctness and Windows-specific semantic coupling not validated by the schema itself.

## `sources/perfetto/protos/perfetto/config/ftrace/BUILD.gn`
GN proto-library target for ftrace config protos. It packages `frozen_ftrace_config.proto` and `ftrace_config.proto` under a templated `@TYPE@` target using Perfetto build helpers. Integration role is build-time source aggregation for one of the core data-source config families. Risk is low; changes mainly affect generated proto availability.

## `sources/perfetto/protos/perfetto/config/ftrace/frozen_ftrace_config.proto`
Defines `FrozenFtraceConfig` with required-in-practice `instance_name` semantics documented in comments. Purpose is selecting the tracefs instance holding previous-boot ftrace data. Integration role is the config payload for `linux.frozen_ftrace`. Risk is operational: wrong or missing instance name makes the source unusable, and the schema does not enforce requiredness.

## `sources/perfetto/protos/perfetto/config/ftrace/ftrace_config.proto`
Large, high-value schema `FtraceConfig` controlling Linux/Android kernel tracing. Important areas are event selection (`ftrace_events`, `atrace_*`, `syscall_events`, `kprobe_events`), buffering/drain behavior (`buffer_size_kb`, `buffer_size_lower_bound`, `drain_period_ms`, `drain_buffer_percent`), encoding/features (`compact_sched`, `print_filter`, `symbolize_ksyms`, `denser_generic_event_encoding`, `disable_generic_events`), advanced tracing (`enable_function_graph`, filters/roots/max depth, `instance_name`, `use_monotonic_raw_clock`, `preserve_ftrace_buffer`), and exclusive single-tenant controls (`tids_to_trace`, `tracefs_options`, `tracing_cpumask`). Integration role is the primary ABI for traced_probes/kernel tracefs setup, with many versioned comments documenting behavioral changes and platform restrictions. Risks are substantial: concurrency restrictions, debuggable-build-only features, kernel-version dependencies, high event bandwidth, and backward-compatibility complexity due to many feature gates and reserved/deprecated fields.

## `sources/perfetto/protos/perfetto/config/gpu/BUILD.gn`
GN proto-library target for GPU-related configs. It groups `gpu_counter_config.proto`, `gpu_renderstages_config.proto`, and `vulkan_memory_config.proto`. Integration role is build-time packaging of GPU tracing config schemas. Study note: no extra deps are declared here, so these protos appear self-contained in this subset.

## `sources/perfetto/protos/perfetto/config/gpu/gpu_counter_config.proto`
Defines `GpuCounterConfig` for GPU counter tracing. Key fields are sampling period, `counter_ids` vs `counter_names`, `fix_gpu_clock`, and the `instrumented_sampling_mode` oneof, especially `InstrumentedSamplingConfig` with `ActivityNameFilter`, TX-range include/exclude globs, and `ActivityRange` skip/count windows. Integration role is both normal counter polling and more selective command-buffer instrumentation based on activity identity/context. Risks are configuration complexity and producer capability dependencies; comments explicitly note name/glob support is descriptor-dependent and `counter_ids`/`counter_names` should not both be used.

## `sources/perfetto/protos/perfetto/config/gpu/gpu_renderstages_config.proto`
Defines `GpuRenderStagesConfig` with `full_loadstore`, `low_overhead`, and repeated `trace_metrics`. Purpose is trading off render-stage granularity against GPU overhead, with `low_overhead` collapsing stages into a single workload stage. Integration role is stage-metric selection for `gpu.renderstages`. Risk is loss of detail when low-overhead mode is enabled, and `full_loadstore` becomes ineffective in that mode.

## `sources/perfetto/protos/perfetto/config/gpu/vulkan_memory_config.proto`
Defines `VulkanMemoryConfig` with two booleans: `track_driver_memory_usage` and `track_device_memory_usage`. Purpose is selective capture of Vulkan memory usage classes. Integration role is the config payload for Vulkan memory tracking data sources. Study note: schema is intentionally minimal and exposes only category enablement.

## `sources/perfetto/protos/perfetto/config/inode_file/BUILD.gn`
GN proto-library target for the deprecated inode-file config. It compiles only `inode_file_config.proto`. Integration role is simply keeping the proto in the generated build graph. Risk is mostly maintenance drift, matching the proto’s own deprecation warning.

## `sources/perfetto/protos/perfetto/config/inode_file/inode_file_config.proto`
Defines deprecated `InodeFileConfig` for inode-to-file mapping scans. Important fields cover scan cadence and batch sizing, `do_not_scan`, mount-point filters, and `MountPointMappingEntry` remapping from mount points to scan roots. Integration role is legacy file/inode enrichment. Main risk is explicit in the file: unmaintained, deprecated, and likely broken on modern systems.

## `sources/perfetto/protos/perfetto/config/interceptor_config.proto`
Defines `InterceptorConfig`, importing `interceptors/console_config.proto`. Key fields are interceptor `name` and optional `console_config`; comments explain it diverts SDK trace packets to alternate sinks. Integration role is cross-cutting rerouting from normal trace buffers to registered interceptors. Risk is support asymmetry: comments note only Perfetto SDK-registered data sources are expected to honor interception.

## `sources/perfetto/protos/perfetto/config/interceptors/BUILD.gn`
GN proto-library target for interceptor-specific configs. It depends on `../../common:@TYPE@` and builds `console_config.proto`, with Perfetto build helper imports. Integration role is ensuring console interceptor config types are generated with access to shared common protos. Risk is build dependency coupling rather than runtime behavior.

## `sources/perfetto/protos/perfetto/config/interceptors/console_config.proto`
Defines `ConsoleConfig` for the console interceptor. Important symbols are `Output` (`STDOUT`, `STDERR`) and `enable_colors`. Integration role is sink-specific rendering behavior used through `InterceptorConfig.console_config`. Risk is minor and mostly operational: console output is not a trace buffer and may be lossy or environment-dependent.

## `sources/perfetto/protos/perfetto/config/linux/BUILD.gn`
GN proto-library target for Linux-only config in this subset. It compiles `journald_config.proto`; the 2026 copyright indicates recent addition/maintenance. Integration role is bringing the journald config into generated proto outputs. Risk is low and build-scoped.

## `sources/perfetto/protos/perfetto/config/linux/journald_config.proto`
Defines `SystemdJournaldConfig` for `linux.systemd_journald`. Important fields are `min_prio`, `filter_identifiers`, and `filter_units`, giving severity and source-unit filters over journal entries. Integration role is Linux journald log collection with simple server-side filtering semantics. Risks are filter mismatch and a subtle comment/schema mismatch: `min_prio` says “minimum priority” but also says unset `0` captures all priorities equivalently to `7`, so consumers must rely on producer interpretation rather than field name alone.
