# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.c

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.c`
- Purpose: small protocol-dispatch layer that instantiates either BCDC or MSGBUF protocol handlers and validates the handler table.
- Important symbols/configuration: `brcmf_proto_attach()` allocates `struct brcmf_proto`, selects implementation from `drvr->bus_if->proto_type`, and requires key callbacks such as `tx_queue_data`, `hdrpull`, dcmd handlers, peer handlers, and `debugfs_create`. `brcmf_proto_detach()` calls the matching backend detach function.
- Integration role: isolates the rest of the driver from transport/protocol framing differences. PCIe uses `BRCMF_PROTO_MSGBUF`; SDIO/other paths can use `BRCMF_PROTO_BCDC`.
- Dependencies: `bcdc.h`, `msgbuf.h`, generic driver/core state, and Linux allocation APIs.
- Risks: failure path collapses many distinct backend errors into `-ENOMEM`, so caller diagnostics are coarse. Handler validation is partial: optional hooks are allowed elsewhere, but these core hooks must be installed.
- Study notes: this file is glue, not protocol logic. Real behavior lives in backend attach/detach implementations.
