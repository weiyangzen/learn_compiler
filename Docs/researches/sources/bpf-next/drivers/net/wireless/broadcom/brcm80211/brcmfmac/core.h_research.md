# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.h`
- Purpose: primary driver-wide types and public core-layer API.
- Important symbols: `struct brcmf_pub` is the driver instance, aggregating bus/proto/wiphy/config state, interface tables, reorder flows, feature/quirk flags, revision info, reset work, and vendor-specific fwvid hooks; `struct brcmf_if` models a firmware interface plus netdev/cfg80211 state.
- Dependencies: cfg80211, firmware event layer, and many later modules depend on these structures for shared state.
- Integration role: acts as the central ABI for internal brcmfmac subsystems.
- Risks/study notes: `iflist` is indexed by `bsscfgidx` while `if2bss` maps firmware `ifidx`; many correctness conditions in `core.c` depend on keeping those arrays synchronized.
