# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbh24.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh24.h`
Header-only public interface for the LNBH24 supply/control IC, exposing bit definitions for the one-byte control register and the `lnbh24_attach()` prototype. The attach function is conditionally available under `CONFIG_DVB_LNBP21`, reflecting that the implementation is shared with `lnbp21.c`.

Integration role is SEC/LNB power control layered onto an existing `dvb_frontend`. Study note: the Kconfig guard name is non-obvious but matches the shared implementation file rather than a dedicated `lnbh24.c`.
