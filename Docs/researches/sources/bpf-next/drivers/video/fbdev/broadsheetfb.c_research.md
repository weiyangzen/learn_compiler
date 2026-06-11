# Research: sources/bpf-next/drivers/video/fbdev/broadsheetfb.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/broadsheetfb.c`
- Architecture-independent fbdev driver for the E-Ink Broadsheet controller: abstracts transport through board callbacks, initializes panel timing from `panel_table[]`, pushes framebuffer contents to the controller, and can rewrite waveform firmware into controller SPI flash via a sysfs attribute.
- Key pieces: transport split between GPIO and MMIO helpers (`broadsheet_send_command`, `broadsheet_write_reg`, burst writers); firmware/SPIFLASH path (`broadsheet_store_waveform_to_spiflash`, `broadsheet_loadstore_waveform`); deferred-IO update path (`broadsheetfb_dpy_deferred_io`, `broadsheetfb_dpy_update_pages`, `broadsheetfb_dpy_update`). Dependencies are `video/broadsheetfb.h`, board-supplied ops in `struct broadsheet_board`, firmware loading, vmalloc framebuffer storage, and fb deferred I/O.
- Risks/study notes: `broadsheet_spiflash_rewrite_sector()` appears to mix absolute flash addresses with sector-relative buffer offsets/lengths, which is a likely correctness bug; waveform storage is serialized with `io_lock`, but display init/update code is heavily command-sequence dependent and timing-sensitive; the damage callbacks trigger full display updates, so write amplification may be high.
