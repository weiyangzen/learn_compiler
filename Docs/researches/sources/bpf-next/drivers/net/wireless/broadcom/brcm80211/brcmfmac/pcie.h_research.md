# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pcie.h

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pcie.h`
- Purpose: minimal public header for the PCIe transport.
- Important symbols/configuration: `struct brcmf_pciedev` only links the generic `struct brcmf_bus *bus` with opaque transport-private `struct brcmf_pciedev_info *devinfo`.
- Integration role: gives other brcmfmac modules a stable handle type without exposing the large private PCIe state definition.
- Dependencies: relies on forward declarations from other headers; this file intentionally avoids including the full PCIe internals.
- Risks: very thin abstraction; most real behavior is hidden in `pcie.c`, so callers must not assume anything beyond the two pointer links.
- Study notes: treat this as the bridge type stored in `bus_priv.pcie`.
