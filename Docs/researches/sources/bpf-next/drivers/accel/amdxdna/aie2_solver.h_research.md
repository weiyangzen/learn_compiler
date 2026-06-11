# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_solver.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_solver.h`
- Purpose: public API and data model for the AIE resource solver.
- Key symbols/config: `XRS_MAX_COL`, `aie_part`, `aie_qos_cap`, `aie_qos`, `cdo_parts`, `alloc_requests`, `clk_list_info`, `xrs_action_ops`, `init_config`.
- Dependencies/integration: imported by AIE2 driver code to initialize the solver and submit/release placement requests.
- Risks/study notes: `set_dft_dpm_level` works at device-global scope, not per-request scope; caller is responsible for all locking and validity of `start_cols`/QoS semantics.
