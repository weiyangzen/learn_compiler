# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.h`
- Purpose: STF public interface for attach/detach and runtime antenna/chain/STBC helpers.
- Key symbols: prototypes for `brcms_c_stf_attach`, `brcms_c_tempsense_upd`, `brcms_c_stf_txchain_set`, `brcms_c_stf_stbc_rx_set`, and PHY-header TX antenna selection helpers.
- Dependencies/integration: includes `types.h`; consumed by brcmsmac core when configuring PHY/MAC TX behavior.
- Risks/study notes: most semantic detail is only in `stf.c`; callers need to know band/PHY state is already initialized before using these routines.
