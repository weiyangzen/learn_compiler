# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_2_0_snapshot.h

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_2_0_snapshot.h`
- Purpose: Gen7.2.0 snapshot manifest, extending or overriding Gen7.0.0 coverage for newer hardware.
- Important symbols:
  - Same table families as 7.0.0, with updated `debugbus_blocks`, `shader_blocks`, GPU/GMU ranges, DBGC/RSCC/CPR/GPUCC/DPM leakage ranges, and cluster/SPTP mappings.
  - `gen7_2_0_clusters`, `gen7_2_0_sptp_clusters`, `gen7_2_0_reg_list`, `gen7_2_0_external_core_regs`.
- Dependencies: same snapshot framework types, plus explicit reuse of many `gen7_0_0_*` arrays where register coverage did not change.
- Integration role: per-silicon override layer for snapshot capture; this keeps the collector generic while encoding hardware differences as data.
- Risks:
  - Mixed reuse of 7.0.0 arrays and 7.2.0-specific arrays means correctness depends on knowing exactly which blocks stayed compatible.
  - These manifests are large enough that omissions are more likely than compile-time type errors.
- Study notes: compare this file against 7.0.0 to identify what changed in the hardware model: more slices, more debug blocks, wider GMU coverage, and some LPAC/SP tables with different ranges.
