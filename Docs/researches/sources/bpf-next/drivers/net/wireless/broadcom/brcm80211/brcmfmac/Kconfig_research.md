# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Kconfig

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Kconfig`
- Purpose: config surface for the modern FullMAC `brcmfmac` driver and its bus/protocol variants.
- Important symbols/config: `BRCMFMAC`, hidden protocol selectors `BRCMFMAC_PROTO_BCDC` / `...MSGBUF`, and bus options `SDIO`, `USB`, `PCIE`.
- Dependencies/integration: `SDIO` and `USB` select BCDC; `PCIE` selects MSGBUF; all bus configs select `FW_LOADER`.
- Risks: protocol selection is implicit through bus choice; unsupported combinations are prevented here, so build/runtime assumptions in source rely on these selects.
- Study notes: the file explains why `bcdc.c` is relevant to SDIO/USB but not PCIE.
