# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.h`
- Purpose: public chip/core API and the transport callback contract used by `chip.c`.
- Important symbols: `struct brcmf_chip` exposes chip identity, ChipCommon/PMU capabilities, and RAM metadata; `struct brcmf_core` exposes core ID/revision/base; `struct brcmf_buscore_ops` defines MMIO access and lifecycle hooks.
- Dependencies: `CORE_CC_REG()` assumes `struct chipcregs` from included chipcommon headers; the API is consumed by bus implementations and firmware-loading code.
- Integration role: isolates higher layers from internal `*_priv` structures while letting bus code instantiate chip state via `brcmf_chip_attach()` and manage runtime reset/passive/active transitions.
- Risks/study notes: header comments say `@active` but the callback field is named `activate`; public API depends on callers understanding that `rambase` is only meaningful on some ARM-core families.
