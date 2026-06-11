# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbh25.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh25.h`
Public header for the LNBH25 driver. It defines option bits for DATA2 configuration (`TEN`, `LPM`, `EXTM`), `struct lnbh25_config` (`i2c_address`, `data2_config`), and the Kconfig-guarded `lnbh25_attach()` API.

Integration role is board-level SEC setup for frontends that need external LNB power control. Study note: voltage selection itself is not part of config; runtime voltage changes are handled entirely by the frontend SEC callbacks installed by the C file.
