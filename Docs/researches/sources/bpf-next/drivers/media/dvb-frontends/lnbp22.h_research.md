# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbp22.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp22.h`
Public header for the LNBP22 driver. It defines the three control bits the C file manipulates (`EN`, `VSEL`, `LLC`) and exposes the Kconfig-guarded `lnbp22_attach()` API.

Integration role is small but clear: board code can wrap a frontend with LNB power control. Study note: the header comment still mentions override semantics, but the visible implementation no longer exposes override_set/override_clear parameters.
