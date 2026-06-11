# Research: sources/bpf-next/drivers/bluetooth/btmrvl_sdio.h

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btmrvl_sdio.h`
- Purpose: shared SDIO constants and structs for the Marvell SDIO transport.
- Important symbols/configuration: `SDIO_HEADER_LEN`, `SDIO_BLOCK_SIZE`, firmware transfer sizes, interrupt/status bit definitions, `FIRMWARE_READY`, DMA alignment macros `ALIGN_SZ` / `ALIGN_ADDR`.
- Core structs: `btmrvl_sdio_card_reg` is the per-chip register layout; `btmrvl_sdio_card` is runtime state for one SDIO function; `btmrvl_sdio_device` is the probe-time descriptor chosen from the ID table.
- Dependencies/integration: consumed by `btmrvl_sdio.c`; references `struct sdio_func`, `struct btmrvl_private`, and DT wake state.
- Risks: register struct fields are optional for some chips, so callers must respect capability flags like `int_read_to_clear` and `supports_fw_dump`; `ALLOC_BUF_SIZE` is derived from HCI and command buffer assumptions and is central to RX validation.
- Study notes: the header makes the Marvell driver strongly table-driven; most chip support differences become register offsets and booleans rather than separate codepaths.
