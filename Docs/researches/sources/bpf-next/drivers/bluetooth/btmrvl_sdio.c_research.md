# Research: sources/bpf-next/drivers/bluetooth/btmrvl_sdio.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btmrvl_sdio.c`
- Purpose: Marvell BT-over-SDIO transport driver. It binds SDIO device IDs, loads helper/firmware images, moves HCI traffic over SDIO, handles suspend/resume, and exposes firmware dump data through `devcoredump`.
- Important symbols/configuration: `mem_type_mapping_tbl` drives firmware dump memory regions; `btmrvl_sdio_card_reg` tables encode chip-specific register maps; `btmrvl_sdio_device` tables map IDs to firmware paths and capabilities; `btmrvl_sdio_probe()/remove()` are the lifecycle entry points.
- Data path: RX uses `btmrvl_sdio_read_rx_len()` plus `btmrvl_sdio_card_to_host()` to read an SDIO frame, strip the 4-byte SDIO header, classify packet type, and forward into `hci_recv_frame()`. TX uses `btmrvl_sdio_host_to_card()` with DMA-aligned bounce buffers when needed.
- Firmware/control path: `btmrvl_sdio_download_helper()` and `btmrvl_sdio_download_fw_w_helper()` implement the staged boot protocol; `btmrvl_sdio_verify_fw_download()` waits for `FIRMWARE_READY`; interrupt handling splits into read-to-clear vs write-to-clear chips via `btmrvl_sdio_interrupt()`.
- Dependencies/integration: relies on SDIO/MMC APIs, firmware loader, PM wakeup APIs, devicetree IRQ lookup, `devcoredump`, and Marvell common code from `btmrvl_drv.h` / `btmrvl_sdio.h` such as `btmrvl_add_card()`, `btmrvl_interrupt()`, `btmrvl_register_hdev()`, `btmrvl_enable_hs()`.
- Risks: `user_rmmod` and `sdio_ireg` are module-global, so state is shared across all devices; `btmrvl_sdio_probe_of()` returns `-1` for missing DT data but probe ignores that, so it behaves as “optional DT” not a hard failure; firmware download and dump flows are register/protocol fragile and depend on exact chip tables; coredump buffers are accumulated in RAM before publishing.
- Study notes: follow the sequence `register_dev -> disable ints -> download fw -> enable ints -> add_card -> register_hdev`; chip variation is almost entirely table-driven; PM wake support is split between generic SDIO host power retention and an optional platform IRQ named from DT.
