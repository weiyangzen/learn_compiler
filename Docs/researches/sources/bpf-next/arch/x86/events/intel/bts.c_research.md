# Research: sources/bpf-next/arch/x86/events/intel/bts.c

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/intel/bts.c`
- Purpose: Intel BTS perf PMU implementation using DS/BTS hardware plus perf AUX buffers for instruction trace capture.
- Important symbols:
  - `struct bts_ctx`: per-CPU tracing context with active `perf_output_handle`, saved DS state, and a small state machine.
  - `enum BTS_STATE_*`: distinguishes no AUX transaction, AUX active but tracing paused, and tracing active.
  - `struct bts_buffer`: describes AUX-backed physical buffers, supports snapshot/overwrite mode, tracks record-aligned size/head/data_size.
  - `bts_buffer_setup_aux()` / `bts_buffer_reset()` / `bts_update()`: AUX buffer construction, threshold/window management, and BTS write-pointer accounting.
  - `bts_event_start()/stop()/add()/init()`: PMU lifecycle around AUX begin/end and `intel_pmu_enable_bts()/disable_bts()`.
  - `intel_bts_interrupt()`: BTS PMI service path that finalizes current AUX chunk and arms the next one.
- Configuration/interface:
  - PMU registers as `"intel_bts"` with `PERF_PMU_CAP_AUX_NO_SG | PERF_PMU_CAP_ITRACE | PERF_PMU_CAP_EXCLUSIVE`.
  - Rejects use when PTI is enabled and requires DTES64+BTS CPU features.
  - `exclude_kernel` requires `perf_allow_kernel()` because BTS can still leak kernel addresses.
- Dependencies/integration:
  - Tied to Intel debug store (`cpu_hw_events.ds`), AUX output APIs, x86 exclusive-resource tracking (`x86_add_exclusive(x86_lbr_exclusive_bts)`), hardware reservation, and Intel PMU BTS enable/disable helpers.
  - Coexists with PMIs by explicit local enable/disable helpers (`intel_bts_enable_local`, `intel_bts_disable_local`) around interrupt handling.
- Risks/quirks:
  - Buffer management is alignment-sensitive: records are fixed 24 bytes and physical sub-buffers may need displacement/padding.
  - Overwrite mode only allows a single physical buffer to avoid interrupts.
  - State ordering is enforced with `WRITE_ONCE`, barriers, and DS shadow restore; misuse can race PMIs vs PMU callbacks.
  - Driver is disabled under PTI because BTS writes through mappings unavailable in the required execution contexts.
- Study notes:
  - Separate two concerns: AUX buffer bookkeeping and PMU state transitions.
  - The most important correctness points are `bts_buffer_reset()` space calculations and the ACTIVE/INACTIVE/STOPPED transitions around PMI handling.
