# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_dscl.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_dscl.c`
- Purpose: full DCN4.01 scaler implementation, including DSCL mode selection, line-buffer sizing, coefficient programming, EASF, iSharp, and manual scaling.
- Important symbols: `dpp401_dscl_get_dscl_mode`, `dpp401_power_on_dscl`, `dpp401_dscl_set_lb`, `dpp401_dscl_set_scaler_filter`, `dpp401_dscl_set_scl_filter`, `dpp401_dscl_find_lb_memory_config`, `dpp401_dscl_set_manual_ratio_init`, `dpp401_dscl_program_easf`, `dpp401_dscl_program_isharp`, `dpp401_dscl_set_scaler_manual_scale`.
- Dependencies: filter-table getters like `get_filter_*tap_64p`, fixed-point helpers, `dscl_prog_data` when SPL is enabled, and the expanded register set from `dcn401_dpp.h`.
- Integration role: this is the main DCN401/42 DSCL backend used by the vtable to program scaling and enhancement hardware.
- Risks: large stateful function with many side effects; `memcmp` on full `scaler_data` is brittle if padding or irrelevant fields matter; commented-out alternate LB code indicates unfinished cleanup; blur/scale coefficients share RAM with normal scaler coefficients, making ordering important.
- Study notes: the control flow in `dpp401_dscl_set_scaler_manual_scale` is the key path to follow when studying DCN4 scaling behavior.
