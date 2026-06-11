# Research: sources/bpf-next/arch/x86/events/intel/pt.c

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/pt.c`
- Purpose: Intel Processor Trace PMU driver for `perf` on x86. It validates event config, exposes PT capabilities via sysfs, manages AUX buffers/ToPA state, programs PT MSRs, and handles PT PMI/NMI flow.
- Important symbols/config: `pt_pmu`, per-CPU `pt_ctx`, `pt_caps[]`, `PT_CONFIG_MASK`, `RTIT_CTL_*` handling, ToPA helpers (`topa_alloc`, `pt_buffer_*`), address filter support, and PMU callbacks wired in `pt_init()`.
- Dependencies: x86 CPUID/MSR helpers, perf AUX buffer APIs, address-filter core (`perf_event_addr_filters_*`), VMX interaction, and struct definitions from `pt.h` plus `asm/intel_pt.h`.
- Integration role: registers the `intel_pt` PMU, publishes `caps/`, `format/`, and timing sysfs groups, enforces exclusivity with LBR/PT, and bridges perf event lifecycle to PT hardware state.
- Risks: heavy concurrency around PMI/start/stop/pause/resume; correctness depends on precise barriers and `READ_ONCE`/`WRITE_ONCE`. ToPA wrap/marker logic is subtle and architecture-specific. Several branches encode errata workarounds and legacy userspace compatibility, so behavior changes are easy to regress.
- Study notes: track the main control path `pt_event_init` -> `pt_event_add/start` -> `pt_config*` -> `intel_pt_interrupt` -> `pt_event_stop`. Single-range vs ToPA mode, snapshot vs overwrite mode, and VMX-off/PT partial-trace handling are the key mode splits.
