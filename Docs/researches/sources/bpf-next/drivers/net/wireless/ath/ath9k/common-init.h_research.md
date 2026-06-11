# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-init.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-init.h`
Declares the shared channel/rate/HT initialization helpers. It is a thin interface layer used wherever ath9k-family drivers need to populate bands or refresh HT caps after chainmask changes. Study note: `ath9k_cmn_reload_chainmask` implies HT capabilities are not immutable and must be recomputed after runtime chainmask updates.
