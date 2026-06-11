# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.c

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.c`
- FPU-required execution path for DML2.1: initialization/reinit, validation, full mode programming, DC-state programming extraction, and mcache programming generation.
- Main control flow:
  - `dml21_init` stores config, injects DC debug-forced pstate options, populates DML init params, then calls `dml2_initialize_instance`.
  - `dml21_validate` dispatches either support-only (`dml21_check_mode_support`) or full programming (`dml21_mode_check_and_programming`).
  - Full programming maps DC state into DML config, builds programming, optionally maps HW resources/phatoms, allocates mcache, copies clocks/watermarks, and builds FAMS2 payloads.
- Dependencies are broad: DML top-level APIs, translation helpers, utils, DC resource mapping, FPU wrapper types, and DC callback suites.
- Integration role: this is the actual execution engine that turns a `dc_state` into DML feasibility plus concrete programming artifacts.
- Risks:
  - In `dml21_calculate_rq_and_dlg_params`, `max_supported_dispclk_khz` and `max_supported_dppclk_khz` index `clk_values_khz[num_clk_values]` when `num_clk_values > 1`; with normal count semantics that is an off-by-one read.
  - The code repeatedly scrubs and re-adds phantom streams/planes around validation/programming, so ordering with external state management is sensitive.
  - `dml21_prepare_mcache_programming` uses plane indices from prior mapping state; stale mapping or phantom count drift would misaddress per-plane programming arrays.
- Study note: this file is the best map of the end-to-end DML2.1 workflow in DC: config import, mode check, programming build, resource mapping, clock/watermark export.
