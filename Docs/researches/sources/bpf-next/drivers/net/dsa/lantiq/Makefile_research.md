# Research: sources/bpf-next/drivers/net/dsa/lantiq/Makefile

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/Makefile`
- Purpose: object composition for Lantiq/MaxLinear DSA drivers.
- Important symbols/config:
  - `lantiq_gswip.o` built for `CONFIG_NET_DSA_LANTIQ_GSWIP`.
  - `lantiq_gswip_common.o` built for `CONFIG_NET_DSA_LANTIQ_COMMON`.
  - `mxl-gsw1xx.o` built for `CONFIG_NET_DSA_MXL_GSW1XX`.
- Dependencies/integration:
  - Encodes the split between front-end drivers and shared common logic.
- Risks:
  - None in code path terms; this is straightforward build wiring.
- Study notes:
  - Useful map for finding which runtime code is shared versus family-specific.
