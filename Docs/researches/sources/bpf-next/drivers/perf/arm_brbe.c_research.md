# Research: sources/bpf-next/drivers/perf/arm_brbe.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_brbe.c`
- Purpose: Arm64 BRBE helper layer for perf branch stacks. It validates branch sampling filters, programs BRBE system registers, reads branch record banks, translates BRBE metadata into `perf_branch_entry`, and filters records post-capture per event privileges/types.
- Important symbols/configuration: `brbe_branch_attr_valid()`, `brbe_probe()`, `brbe_enable()/disable()`, `brbe_read_filtered_entries()`; banked record access via `select_brbe_bank()` and `get_brbsrc/brbtgt/brbinf_reg()`; `brbe_type_to_perf_type_map`; branch filter synthesis into `BRBFCR_EL1` and `BRBCR_EL1`.
- Dependencies/integration: depends on arm64 sysreg definitions/macros from `arm_brbe.h`/architecture headers and perf arm PMU state (`struct arm_pmu`, `pmu_hw_events`). It is not a standalone PMU driver; it augments CPU PMUs that support BRBE.
- Risks/constraints: support is intentionally narrow to BRBE versions/formats known by the driver; unsupported perf branch filter bits are rejected up front; VHE/hyp-mode handling is special-cased and subtle; privilege/type filtering is partly post-processed because hardware state is merged across all active events, so records may be zero-masked or dropped after capture.
- Study notes: the key design split is hardware filter programming for the union of active events, then per-event software filtering on readout. The record validity states (`full/source-only/target-only`) materially affect which fields are safe to expose.
