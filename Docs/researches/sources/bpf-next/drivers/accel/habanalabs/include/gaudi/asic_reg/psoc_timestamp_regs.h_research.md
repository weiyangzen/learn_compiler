# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_timestamp_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_timestamp_regs.h`
Auto-generated register map for a `PSOC_TIMESTAMP` block. Important symbols are the core counter control/status/value registers (`CNTCR`, `CNTSR`, `CNTCVL`, `CNTCVU`), a frequency ID register (`CNTFID0`), and identification registers (`PIDR*`, `CIDR*`). Dependencies are minimal here: callers need only MMIO helpers and any bit definitions for the timer control/status fields. Integration role is exposing a free-running or system timestamp source plus discoverability/identification metadata. Risks/study notes: `CNTCVL`/`CNTCVU` is a split counter read, so consumers usually need a safe high/low sampling pattern to avoid torn 64-bit reads.
