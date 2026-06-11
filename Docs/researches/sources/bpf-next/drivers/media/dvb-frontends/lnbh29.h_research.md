# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbh29.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh29.h`
Public header for the LNBH29 driver. It exposes the `LNBH29_DATA_COMP` configuration bit, `struct lnbh29_config`, and the Kconfig-guarded `lnbh29_attach()` prototype.

Its integration role is narrow: provide board code a way to pass initial data-register configuration and hook SEC voltage control into a frontend. Study note: compared with LNBH25, the config surface is smaller because tone handling is not configured here.
