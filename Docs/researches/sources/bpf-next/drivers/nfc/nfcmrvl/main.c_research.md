# Research: sources/bpf-next/drivers/nfc/nfcmrvl/main.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/main.c`
- Purpose: common Marvell NCI glue shared by UART/I2C/SPI/USB transports.
- Important symbols: `nfcmrvl_nci_ops`, `nfcmrvl_nci_register_dev()`, `nfcmrvl_nci_unregister_dev()`, `nfcmrvl_nci_recv_frame()`, `nfcmrvl_chip_reset()`, `nfcmrvl_chip_halt()`.
- Dependencies: NCI core allocation/registration, GPIO reset handling, firmware downloader init/deinit, and transport `if_ops`.
- Integration role: owns `struct nfcmrvl_private`, allocates the `nci_dev`, sets transport headroom/tailroom, wraps outgoing packets with the optional HCI mux header, and dispatches incoming frames either to the firmware-downloader path or normal NCI receive path.
- Risks: unregister calls `nci_unregister_device()` before checking `fw_download_in_progress`; the object is still used afterward, so ordering matters. HCI-mux stripping is purely pattern-based and drops non-NFC HCI packets. Reset-GPIO acquisition failures are logged but not fatal.
- Study notes: the common setup sets `NFCMRVL_PB_BAIL_OUT` in `setup()`, and SPI gets extra headroom/tailroom because its transport appends framing outside the NCI payload.
