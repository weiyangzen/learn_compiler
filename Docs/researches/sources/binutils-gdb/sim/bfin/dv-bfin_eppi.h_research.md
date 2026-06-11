# Research: sources/binutils-gdb/sim/bfin/dv-bfin_eppi.h

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_eppi.h`
Thin wrapper header that includes `dv-bfin_ppi.h`. Its integration role is to reuse the old-PPI control bit definitions (`PORT_EN`, `PORT_DIR`) for EPPI rather than defining a separate bit namespace here.
