# Research: sources/bpf-next/arch/powerpc/kernel/rtas_flash.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rtas_flash.c`
- Purpose: kernel module providing procfs-driven firmware flash upload, validation, management, and reboot-time application via RTAS flash methods.
- Important symbols: `flash_block_list` models the uploaded image in RTAS-sized 4K chunks; `rtas_flash_write()` accumulates chunk pages; `flash_list_valid()` sanity-checks the assembled image; `validate_flash()` and `manage_flash()` call `ibm,validate-flash-image` and `ibm,manage-flash-image`; `rtas_flash_firmware()` translates the list to firmware format and invokes `ibm,update-flash-64-and-reboot`.
- Dependencies: RTAS tokens/calls, `rtas_data_buf` and `rtas_data_buf_lock`, procfs, reboot hook `rtas_flash_term_hook`, and event-scan shutdown via `rtas_cancel_event_scan()`.
- Integration role: plugs into `rtas.c` termination flow so a staged image gets applied only during `SYS_RESTART`; also uses the shared RTAS data buffer for validation and the progress display.
- Risks: firmware flashing is inherently high-stakes; module mutates linked lists in place just before reboot and intentionally sets `rtas_firmware_flash_list = NULL` early because rollback is hard; proc writes are only loosely structured; data/address fields are rewritten to big-endian physical RTAS format, so type-size assumptions matter.
- Study notes: the proc manifest table (`rtas_flash_files[]`) is the main interface map; watch the distinction between local virtual assembly-time structures and the final RTAS wire format with 64-bit big-endian physical addresses.
