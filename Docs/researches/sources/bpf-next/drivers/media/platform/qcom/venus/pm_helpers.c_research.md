# Research: sources/bpf-next/drivers/media/platform/qcom/venus/pm_helpers.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/pm_helpers.c`
- Purpose: power-management and performance-scaling layer for Venus core/vcodec clocks, PM domains, resets, bandwidth voting, and dynamic core assignment.
- Important symbols: clock helpers (`core_clks_*`, `vcodec_clks_*`), load computation (`load_per_instance()`, `load_scale_v1()`, `load_scale_v4()`), bandwidth mapping (`mbs_to_bw()`, `load_scale_bw()`), v4/v6 multi-core logic (`decide_core()`, `acquire_core()`, `release_core()`), and versioned `venus_pm_ops` tables.
- Dependencies: broad kernel PM/clock/icc/reset/OPP APIs, `core.h`, `hfi_parser.h` capability helpers, `hfi_platform.h` frequencies, `hfi_venus_io.h` power-control registers, and session property setters via `hfi_session_set_property()`.
- Integration role: abstracts per-generation power sequencing and scaling so decoder/encoder/core code can request PM actions through `venus_pm_ops`; also decides encoder low-power mode and video-core placement on newer hardware.
- Risks and study notes: the load-to-bandwidth lookup loop in `mbs_to_bw()` is non-obvious and should be checked against table sort order assumptions. `legacy_binding` is global static state, so behavior is process-wide per module, not per-core. Core-assignment logic mixes throughput, per-core frequency coefficients, and low-power mode transitions, making it a high-regression area.
