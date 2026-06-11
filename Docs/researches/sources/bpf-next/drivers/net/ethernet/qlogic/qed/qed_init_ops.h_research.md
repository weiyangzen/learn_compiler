# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_ops.h

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_ops.h`
- Purpose: declarations/macros for the init-ops runtime infrastructure.
- Important symbols: `qed_init_iro_array`, `qed_init_run`, `qed_init_alloc/free`, `qed_init_store_rt_reg`, `qed_init_store_rt_agg`, `STORE_RT_REG`, `OVERWRITE_RT_REG`, `STORE_RT_REG_AGG`, `qed_gtt_init`.
- Configuration/constants: no major policy constants; most value comes from store macros that abstract runtime-array staging.
- Dependencies: includes `qed.h`; relies on core types and runtime-array storage inside `qed_hwfn`.
- Integration role: shared header between init-op executor and feature-specific code that populates runtime values, especially `qed_init_fw_funcs.c` and interrupt setup code.
- Risks: `OVERWRITE_RT_REG` is just an alias of `STORE_RT_REG`, so there is no semantic protection against accidental overrides.
- Study notes: treat this as the small API surface for “write intended init value now, flush later during init sequence.”
