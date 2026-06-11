# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_sdp.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_sdp.c`
- Purpose: AF-side detection and bookkeeping for SDP PFs/VFs and their programmable channel information.
- Important symbols: `is_sdp_pfvf()`, `is_sdp_pf()`, `is_sdp_vf()` classify PCI functions; `rvu_sdp_init()` discovers SDP PFs either from firmware channel data or by scanning PCI devices with `PCI_DEVID_OTX2_SDP_PF`; mailbox handlers `rvu_mbox_handler_set_sdp_chan_info()` and `rvu_mbox_handler_get_sdp_chan_info()` exchange SDP channel metadata.
- Dependencies: PCI core APIs (`pci_get_device`, `pci_dev_put`), AF helpers (`rvu_get_pf`, `rvu_get_pfvf`, `rvu_get_blkaddr`, `rvu_read64`), and NIX register constants (`NIX_AF_CONST1`).
- Integration role: bridges board/firmware SDP discovery to PF/VF state so other AF/NIC code can treat SDP functions specially and know their channel ranges.
- Risks: `sdp_pf_num[]` is a static global shared across all `rvu` instances, so multi-device behavior depends on external discipline. The bus-number-to-PF mapping (`pdev->bus->number - 1`) is a hardware/platform assumption. `rvu_mbox_handler_set_sdp_chan_info()` assumes `pfvf->sdp_info` is already allocated.
- Study notes: the programmable-channel path uses AF hardware capability state (`hw->cap.programmable_chans`) and falls back to legacy fixed constants when unsupported.
