# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.c`
- Purpose: Broadcom CDC/BCDC control and data protocol implementation used by `brcmfmac` over SDIO/USB-class buses.
- Important symbols: `struct brcmf_proto_bcdc_dcmd` for ioctl/DCMD exchange; `brcmf_proto_bcdc_msg/query_dcmd/set_dcmd()` for control path; `brcmf_proto_bcdc_hdrpush/hdrpull()` for per-packet headers; attach/detach hooks populate `drvr->proto` vtable; flow-control integration goes through `brcmf_fws_*`.
- Dependencies/integration: sits between `brcmf_pub` and `brcmf_bus_*` transport ops, and between data packets and the firmware-signaling (`fwsignal`) layer; selected by Kconfig for SDIO/USB.
- Risks: request/response pairing relies on monotonically increasing `reqid` and limited retry logic; control buffers are copied through a fixed internal message area; header parsing must reject wrong protocol versions and invalid interface indices cleanly.
- Study notes: split the file into control path (DCMD) and data path (BCDC header + FWS); that makes the design much easier to follow.
