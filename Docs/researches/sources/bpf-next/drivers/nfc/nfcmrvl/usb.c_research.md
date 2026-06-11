# Research: sources/bpf-next/drivers/nfc/nfcmrvl/usb.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/usb.c`
- Purpose: USB transport for Marvell NCI devices with autosuspend-aware bulk I/O.
- Important symbols: `struct nfcmrvl_usb_drv_data`, `tx_anchor`/`bulk_anchor`/`deferred`, `nfcmrvl_submit_bulk_urb()`, `nfcmrvl_usb_nci_open/close/send()`, suspend/resume helpers.
- Dependencies: USB bulk URBs, autosuspend PM, common Marvell core, and NCI RX/TX dispatch.
- Integration role: submits persistent bulk-in URBs, sends bulk-out URBs, defers TX during suspend, and disables firmware download support.
- Risks: `nfcmrvl_bulk_complete()` and resume path test `NFCMRVL_NCI_RUNNING` against `drv_data->flags`, but that bit is managed on `priv->flags` elsewhere; this looks like a likely flag-space bug that can suppress RX resubmission/resume logic. Several URB completion paths manually free `setup_packet` even though no setup packet is populated. Deferred URB playback during resume is sensitive to `tx_in_flight` accounting.
- Study notes: unlike the other transports, USB does not implement `nci_update_config()`, so firmware-driven transport retuning is not part of this path.
