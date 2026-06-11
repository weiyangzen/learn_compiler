# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.h`
- Purpose: firmware command constants and inline typed wrappers over the FWIL data APIs.
- Important symbols: command IDs such as `BRCMF_C_GET_REVINFO`, `BRCMF_C_SET_MONITOR`, `BRCMF_C_GET_VAR`, and `BRCMF_C_SET_VAR`; typed inline helpers for integer set/get/query across cmd, iovar, bsscfg, and xtlv operations.
- Dependencies: requires `struct brcmf_if` and the FWIL implementations in `fwil.c`.
- Integration role: gives the rest of brcmfmac a concise, endian-safe way to issue firmware commands without duplicating buffer marshalling.
- Risks/study notes: command numbers are firmware ABI, not self-describing enums; misuse of the typed wrappers can still happen if caller-provided buffer sizes or expected endianness do not match firmware payload formats.
