# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_utils.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_utils.h`
- Purpose: shared utility header exposing packet queue structures/APIs, bit helpers, mask helpers, spin-wait macro, and revision-string APIs.
- Key symbols: `SPINWAIT`, bit macros `setbit/clrbit/isset`, `struct pktq_prec`, `struct pktq`, `pktq_*` inline queries, `brcmu_maskset16/32`, `brcmu_maskget16/32`.
- Dependencies/integration: included across Broadcom wireless code; the `.c` implementation for queue/string helpers lives in `brcmutil/utils.c`.
- Risks/study notes: bit macros operate on raw byte arrays and do not bounds-check; `SPINWAIT` performs busy waits with caller-managed post-checking, so misuse can cause long CPU spins.
