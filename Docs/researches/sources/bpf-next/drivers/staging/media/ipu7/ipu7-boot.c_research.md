# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-boot.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-boot.c`
- Purpose: host-side firmware boot/start/stop implementation for IPU7 subsystems.
- Important symbols: `struct ipu7_boot_context`, `contexts[]`, `ipu7_boot_init_boot_config()`, `ipu7_boot_start_fw()`, `ipu7_boot_stop_fw()`, `ipu7_boot_cell_reset/start/stop()`.
- Dependencies: boot ABI, bus/buttress/dma/syscom/platform register headers.
- Integration role: prepares boot config DMA memory, queue memory, boot registers, cell reset/start sequencing, and interprets firmware boot states.
- Risks: boot config and queue memory are separate allocations; if queue allocation fails after boot-config allocation, the caller must release both through `ipu7_boot_release_boot_config()`. Poll-based sequencing is timeout sensitive and hardware-specific.
- Study notes: `get_fw_boot_reg_addr()` shows how ISYS vs PSYS share the same buttress boot register window with offsetting by `IA_GOFO_FW_BOOT_ID_MAX`.
