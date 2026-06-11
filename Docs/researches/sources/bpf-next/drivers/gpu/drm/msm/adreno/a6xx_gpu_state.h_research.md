# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu_state.h

Source group: `group-001710-219a011804da`
Grouped report: `Docs/researches/groups/group-001710-219a011804da_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu_state.h`
- Purpose: static snapshot metadata for A6xx/Gen7 crash-state capture: register ranges, cluster layouts, shader block definitions, indexed-register banks, GMU register sets, and debugbus block inventories.
- Important symbols:
  - Metadata structs: `a6xx_cluster`, `a6xx_dbgahb_cluster`, `a6xx_registers`, `a6xx_indexed_registers`, `a6xx_debugbus_block`, `gen7_sel_reg`, `gen7_cluster_registers`, `gen7_sptp_cluster_registers`, `gen7_shader_block`, `gen7_reg_list`.
  - Core tables: `a6xx_clusters`, `a6xx_dbgahb_clusters`, `a6xx_hlsq_reglist`, `a6xx_shader_blocks`, `a6xx_reglist`, `a6xx_gmu_reglist`, `a6xx_indexed_reglist`, `a7xx_indexed_reglist`, `a7xx_cp_bv_mempool_indexed`, `a6xx_debugbus_blocks`, `a7xx_debugbus_blocks`.
  - Name maps for Gen7 printing: `a7xx_statetype_names`, `a7xx_pipe_names`, `a7xx_cluster_names`.
- Configuration details:
  - A6xx lists are mostly register-pair ranges with `ARRAY_SIZE`-based counts.
  - Gen7 data tends to use `UINT_MAX`-terminated arrays plus selector descriptors.
  - Separate tables exist for VBIF vs GBIF, A660-specific registers, A621/A623 GPUCC ranges, and family-specific debugbus inventories.
- Dependencies:
  - `a6xx.xml.h` and generated Gen7 snapshot headers consumed by the `.c` file.
- Integration role:
  - Pure data-driving layer for `a6xx_gpu_state.c`; it defines what gets dumped and how selectors/context IDs are programmed before reading.
  - Also acts as a compact hardware map for which blocks the driver considers diagnostically useful.
- Risks:
  - Hard-coded spans and IDs are easy to drift from hardware revisions.
  - Caller must gate some tables by family; several arrays are only valid on specific generations.
  - Mixed conventions across A6xx and Gen7 increase maintenance cost.
- Study notes:
  - This file is best read as a catalog, not logic.
  - If snapshot contents look wrong, this metadata is the first place to check before suspecting the dump code.
