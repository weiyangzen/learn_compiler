# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_solver.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_solver.c`
- Purpose: column-partition resource solver used to place hw contexts onto AIE columns and choose a default DPM level from QoS.
- Key symbols/config: `solver_node`, `partition_node`, `solver_rgroup`; `sanity_check()`, `set_dpm_level()`, `allocate_partition()`, `xrs_allocate_resource()`, `xrs_release_resource()`, `xrsm_init()`.
- Dependencies/integration: consumes `init_config`/`xrs_action_ops` from `aie2_solver.h`; `aie2_pci.c` wires callbacks so allocation creates/destroys firmware contexts and updates default DPM through `set_dft_dpm_level`.
- Risks/study notes: explicit comment says there is no internal locking; sharing policy is simplistic (`exclusive` always false); free-partition search depends on caller-provided `start_cols[]` ordering and bitmap state, so fragmentation behavior is worth testing.
