# Research: sources/bpf-next/tools/perf/util/arm-spe.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/arm-spe.c`
- Purpose: implements Arm SPE decoding inside perf’s AUX trace framework, converting raw SPE packets into synthesized perf samples for cache/TLB/memory/branch/instruction views.
- Important symbols: `struct arm_spe` owns session state, metadata, synthesized event IDs, and time conversion; `struct arm_spe_queue` owns per-queue decoder/buffer/thread state; `arm_spe_process_auxtrace_info()` wires the decoder into `session->auxtrace`; `arm_spe_sample()` decides which synthesized events to emit from one decoded `arm_spe_record`.
- Configuration/dependencies: depends heavily on `auxtrace.[ch]`, `perf_session`, `machine`, `thread`, `perf_tsc_conversion`, and the external Arm decoder APIs (`arm-spe-decoder/*`). Metadata layout comes from `arm-spe.h`; CPU MIDR matching uses arm64 cputype helpers.
- Integration role: participates in ordered-event replay. AUXTRACE records are queued, decoded in timestamp order via `auxtrace_heap`, and emitted as synthetic samples with perf sample fields populated (`ip`, `addr`, `phys_addr`, `data_src`, branch stack, SIMD flags, etc.).
- Risks: correctness depends on ordered events and usable timestamps unless “timeless” mode is active; old metadata version 1 forces less accurate data-source decoding; per-thread mode on heterogeneous systems can lose CPU-specific metadata lookup; decode errors are skipped and processing continues; branch stack support is intentionally capped to two entries (`PBT + TGT`), even if larger sizes are requested.
- Study notes: the most important paths are `arm_spe_process_event()` -> queue update/process -> `arm_spe_run_decoder()` -> `arm_spe_sample()`, plus the data-source synthesis path `arm_spe__synth_data_source()` / `arm_spe__synth_ds()` for vendor-specific memory attribution.
