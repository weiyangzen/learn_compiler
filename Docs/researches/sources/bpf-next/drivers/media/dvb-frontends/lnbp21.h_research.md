# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbp21.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp21.h`
Public header for LNBP21 with bit definitions for the device control register and the Kconfig-guarded `lnbp21_attach()` prototype. Comments document the semantic meaning of each bit, including read-only fault bits and writable enable/voltage/tone/current-limit controls.

Its integration role is shared SEC power/tone support for satellite frontends. Study note: `lnbh24.h` reuses this implementation, so these bit definitions are only part of the overall shared-LNB story.
