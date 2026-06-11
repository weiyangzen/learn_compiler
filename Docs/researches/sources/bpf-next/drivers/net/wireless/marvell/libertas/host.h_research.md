# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/host.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/host.h`
- Purpose: central firmware/host ABI header for the classic Libertas driver; it defines command IDs, event codes, power-save actions, and the packed request/response layouts exchanged with firmware.
- Key symbols: `CMD_*` command IDs, `CMD_RET(cmd)` plus `CMD_RET_802_11_ASSOCIATE` exception, MAC/event bitfields, mesh action enums, and the core wire structs `txpd`, `rxpd`, `cmd_header`, `enc_key`, and many `cmd_ds_*` payloads.
- Dependencies/integration: includes `types.h` and `defs.h`; used by transport drivers (`if_sdio.c`, `if_spi.c`, `if_usb.c`), RX/TX paths, mesh support, and command submission code.
- Risks/study notes: nearly every struct is `__packed` and endian-annotated, so layout is firmware-visible ABI; flexible-array members (`iebuf[]`, `tlvbuffer[]`, etc.) require careful size handling; `adhoc_bssdesc` explicitly must not change; several buffers are heuristic-sized (`tlv[128]`, `data[128]`) and could be tight for newer firmware variants.
