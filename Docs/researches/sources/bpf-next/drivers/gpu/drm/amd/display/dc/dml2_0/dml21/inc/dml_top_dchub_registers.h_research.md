# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_dchub_registers.h

Source group: `group-001414-7e58d6950992`
Grouped report: `Docs/researches/groups/group-001414-7e58d6950992_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_dchub_registers.h`
- Purpose: declares the public register-programming payloads that DML emits for DCHUB/HUBP style blocks. Most fields are raw `uint32_t` register values, not higher-level policy values.
- Important symbols: `dml2_display_dlg_regs`, `dml2_display_ttu_regs`, `dml2_display_arb_regs`, `dml2_display_rq_regs`, `dml2_dchub_per_pipe_register_set`, `dml2_dchub_global_register_set`, and watermark selector enum `dml2_dchub_watermark_reg_set_index`.
- Dependencies/integration: depends on `dml2_external_lib_deps.h` for fixed-width integers and `bool`; these structs are embedded later in `dml2_display_cfg_programming` and populated by calc helpers such as `dml2_core_calcs_get_pipe_regs`, `...get_arb_params`, and `...get_watermarks`.
- Risks: mixed `uint32_t` and `bool` fields in `dml2_display_rq_regs` make layout/compiler-ABI assumptions relevant if copied across boundaries; many names encode HW semantics only, so misuse is easy without the matching programming functions.
- Study notes: `rq`/`ttu`/`dlg` are per-pipe, `arb`/watermarks are global, and `mcache` structs are separate because MALL/iMALL programming is built independently.
