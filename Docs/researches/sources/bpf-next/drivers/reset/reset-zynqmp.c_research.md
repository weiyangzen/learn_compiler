# Research: sources/bpf-next/drivers/reset/reset-zynqmp.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-zynqmp.c`
- Purpose: ZynqMP/Versal/Versal Net firmware-mediated reset controller using platform-management firmware APIs.
- Key symbols: `zynqmp_reset_soc_data` defines base firmware reset ID and reset count; assert/deassert/reset all call `zynqmp_pm_reset_assert()` with different actions; one-cell OF spec maps directly to local ID.
- Dependencies/integration: entirely firmware-backed via `xlnx-zynqmp` interface; OF match switches between ZynqMP and Versal reset spaces/counts.
- Risks/study notes: no validation in `of_xlate()` beyond returning `args[0]`; correctness depends on firmware ID numbering matching `reset_id + local_id`.
