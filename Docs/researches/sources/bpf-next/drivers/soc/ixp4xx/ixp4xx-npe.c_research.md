# Research: sources/bpf-next/drivers/soc/ixp4xx/ixp4xx-npe.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/ixp4xx/ixp4xx-npe.c`
- Purpose: IXP4xx Network Processor Engine core driver handling reset, firmware loading, mailbox messaging, and module-style accessors for NPE clients.
- Important symbols/config: global `npe_tab[NPE_COUNT]`; low-level command helpers `npe_cmd_{read,write}`; reset sequence `npe_reset()`; firmware parser `npe_load_firmware()` for block-based images with `FW_MAGIC`; exported messaging API `npe_send_message()/npe_recv_message()`.
- Dependencies/integration: maps NPE register banks from platform resources, reads reset capability via syscon/regmap CPU feature bits, uses request_firmware for named blobs `NPE-A/B/C`, and populates OF children when present.
- Risks/study notes: reset/firmware logic is tightly hardware-specific and timing-sensitive, with polling loops and debug-context instruction injection. The global `npe_tab` model assumes a single system-wide instance set. Firmware parsing includes endian-swap support and device/NPE ID checks before writing instruction/data memories.
