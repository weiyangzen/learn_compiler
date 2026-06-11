# Research: sources/bpf-next/arch/s390/kernel/perf_cpum_sf.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/perf_cpum_sf.c`
Purpose: implements the s390 CPU Measurement Sampling Facility PMU, including perf event validation, per-CPU hardware reservation, sampling-buffer management, interrupt-driven sample harvesting, AUX-buffer diagnostic mode, and PMU registration.

- Core configuration constants are `PERF_EVENT_CPUM_SF`/`PERF_EVENT_CPUM_SF_DIAG`, mode bits in `SAMPL_FLAGS`, and sampling-buffer limits `CPUM_SF_MIN_SDB`, `CPUM_SF_MAX_SDB`, `CPUM_SF_SDB_DIAG_FACTOR`.
- Major state structs are `sf_buffer`/`aux_buffer` for sample-data-block tables and `cpu_hw_sf` for per-CPU hardware state (`qsi`, `lsctl`, buffer, active event, AUX handle). `DEFINE_PER_CPU(cpu_hw_sf)` is the main anchor.
- Buffer lifecycle is explicit: `alloc_sampling_buffer()` creates a circular SDBT/SDB chain, `realloc_sampling_buffer()` extends it, `free_sampling_buffer()` tears it down. Basic sampling uses internally allocated SDB pages; diagnostic sampling reuses perf AUX pages via `aux_buffer_setup()`.
- Event init path is `cpumsf_pmu_event_init()` -> `__hw_perf_event_init()`: validates raw/hardware event types, rejects branch/callchain/register-stack sampling, translates freq/period with `qsi` limits, reserves global hardware on first event, and allocates per-CPU buffers for basic sampling.
- Runtime control is split across PMU callbacks: `cpumsf_pmu_add/del/start/stop/enable/disable/read/check_period`. `cpumsf_pmu_enable()` also opportunistically extends the buffer based on deferred allocations or observed hardware sample loss.
- Interrupt path is `cpumf_measurement_alert()`: PRA alerts flush samples (`hw_perf_event_update()` or `hw_collect_aux()`), SACA refreshes `qsi`, LSDA/IAE/ISE mark PMU error flags and disable sampling.
- Sample delivery for basic mode converts hardware entries into synthetic `pt_regs` plus `perf_sample_data`; `cpumsf_output_event_pid()` fixes up PID/TID using task lookup because hardware stores namespace-unaware IDs.
- Sysfs ABI is minimal: `events/` initially exposes basic sampling and conditionally diagnostic sampling; `format/event` maps to `config:0-63`. `core_param(cpum_sfb_size, ...)` allows runtime tuning of min/max basic buffer size.
- Risks: substantial concurrency/state coupling between per-CPU flags, hotplug, IRQs, and perf scheduling; partial allocation failure is tolerated, so effective buffer size may be smaller than requested; diagnostic mode correctness depends on careful trailer CAS handling and AUX head/range bookkeeping.
