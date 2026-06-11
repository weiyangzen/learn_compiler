# Research: sources/bpf-next/drivers/net/dsa/lantiq/Kconfig

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/Kconfig`
- Purpose: build-time option definitions for Lantiq/Intel/MaxLinear DSA drivers.
- Important symbols/config:
  - `NET_DSA_LANTIQ_COMMON` is a hidden tristate library target selecting `REGMAP`.
  - `NET_DSA_LANTIQ_GSWIP` enables SoC-integrated GSWIP 2.1 family support and selects `NET_DSA_TAG_GSWIP`.
  - `NET_DSA_MXL_GSW1XX` enables standalone MaxLinear GSW1xx family and selects `NET_DSA_TAG_MXL_GSW1XX` plus `PHY_COMMON_PROPS`.
- Dependencies/integration:
  - Controls objects built in the sibling Makefile.
  - Help text documents supported hardware families and port layouts.
- Risks:
  - `NET_DSA_LANTIQ_COMMON` being hidden means it is only user-visible through dependents; debugging config resolution requires following selects.
- Study notes:
  - The common library is shared by both SoC GSWIP and standalone GSW1xx despite different transports.
