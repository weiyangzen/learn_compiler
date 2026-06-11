# Research: sources/binutils-gdb/sim/bfin/dv-bfin_jtag.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_jtag.c`
Small JTAG/debug model exposing `DSPID` and `DBGSTAT` through the MMR space, with `dspid` initialized from `bfin_model_get_dspid()`. Integration is limited to debug identification/status reads by core software. The file explicitly states it is mostly a stub and omits the larger scan-chain-visible register set.
