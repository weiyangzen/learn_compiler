# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_etf_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_etf_regs.h`
- Purpose: embedded trace FIFO (ETF) register map for the TPC0 EML trace path.
- Important symbols: buffer/status pointers (`RRP`, `RWP`, `RWD`, `RRD`), trigger/control/mode fields, flush/formatter registers (`FFSR`, `FFCR`), integration test registers, lock/claim/auth registers, and peripheral/component IDs.
- Dependencies/integration: receives trace data from upstream STM/funnel fabric and exposes a buffered CoreSight sink for debug software.
- Risks/study notes: ETF blocks typically require unlock through `LAR` before programming; reading/writing buffer pointers with tracing active can race with hardware.
