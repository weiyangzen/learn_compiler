# Research: sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx_pce.h

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx_pce.h`
- Purpose: updated PCE/parser microcode table for MaxLinear GSW1xx.
- Important symbols:
  - Adds `FLAG_SVLAN` and `OUT_STAG0/1` handling versus older GSWIP microcode.
  - `gsw1xx_pce_microcode[]` is labeled as a V22_2X update with IPv6 fixes.
- Dependencies/integration:
  - Referenced by GSW1xx hardware descriptors in `mxl-gsw1xx.c`; loaded through shared `gswip_pce_load_microcode()`.
- Risks:
  - Same as `lantiq_pce.h`: data-only but semantically very dense and hardware-coupled.
- Study notes:
  - Comparing this file to `lantiq_pce.h` highlights parser evolution: stacked VLAN awareness and IPv6 parsing fixes are the main visible differences.
