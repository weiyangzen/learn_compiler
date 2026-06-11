# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core_structs.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core_structs.h`
- This is the central schema for the legacy DML core: enums for hardware/format/policy space, input config structs, support/programming result structs, scratch structs, and register-image structs.
- Important model objects:
  - `display_mode_lib_st`: top-level context containing project id, policy, IP/SOC capabilities, states, support/programming outputs, and reusable scratch storage.
  - `dml_display_cfg_st`: full input display configuration split into `surface`, `plane`, `timing`, `output`, `writeback`, plus HW/clock overrides.
  - `mode_support_st` and `mode_program_st`: massive result/intermediate containers for feasibility, clocks, bandwidth, prefetch, DET/swath sizing, watermarks, TTU/DLG programming, and power-management support.
- The file is built around fixed-size arrays keyed by `__DML_NUM_PLANES__` and two-state dimensions (`[2]`) for combine/non-combine or state comparisons. That makes it deterministic and allocation-free, but strongly couples algorithms to compile-time maxima.
- Integration role: every other legacy DML file reads or writes these structs; parameter bundles like `CalculatePrefetchSchedule_params_st` and scratch-local structs show the code is organized as pure-ish computational kernels with explicit in/out blocks.
- Risks:
  - ABI/layout sensitivity is high: many structs cross module boundaries and include `bool`-like fields, nested arrays, and typedef’d register structs.
  - Pointer-heavy parameter structs rely on caller lifetime and dimensional correctness.
  - State duplication is large; fields such as clocks, swath sizes, and bandwidths appear in multiple “all states / this state / per state” variants, which increases consistency risk.
- Study note: start from `dml_display_cfg_st`, `dml_mode_eval_policy_st`, `dml_mode_support_info_st`, `mode_support_st`, `mode_program_st`, then use the scratch/params structs as a map of the internal algorithm phases.
