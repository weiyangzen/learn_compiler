# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_etr_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_etr_regs.h`
Auto-generated MMIO map for `PSOC_ETR`, likely an Embedded Trace Router/trace sink style block based on register naming. Important groups include ring/buffer pointers and controls (`RSZ`, `RRP`, `RWP`, `CTL`, `MODE`, `BUFWM`), AXI/base-address configuration (`AXICTL`, `DBALO`, `DBAHI`), formatter/flush controls (`FFSR`, `FFCR`, `PSCR`), integration-test registers (`IT*`), and standard CoreSight-like identification/lock registers (`LAR`, `LSR`, `AUTHSTATUS`, `DEVID`, `PERIPHID*`, `COMPID*`). Dependencies are external bitfield definitions and trace-management code. Integration role is providing exact offsets for trace buffer setup, draining, and diagnostics in the PSOC area. Risks/study notes: `DBALO`/`DBAHI` is a 64-bit split address, buffer-pointer ordering matters, and the presence of lock/auth registers implies writes may require unlock/setup ordering.
