# Research: sources/bpf-next/drivers/video/console/sticon.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/console/sticon.c`
Purpose: HP STI firmware-backed text console that delegates character drawing, clears, and block moves to STI ROM/firmware calls. It also supports runtime font replacement per VC.

Important symbols/config: global `sticon_sti`, `font_data[MAX_NR_CONSOLES]`, `sticon_putcs()`, `sticon_scroll()`, `sticon_set_font()`, `sticon_blank()`, and the exported `sti_con` console switch. `sticonsole_init()` fetches the first STI ROM with `sti_get_rom(0)` and takes over all consoles.

Dependencies/integration role: depends on the STI core API, VT/font helpers, CRC32, and fb headers. Font uploads allocate a synthetic `sti_rom_font`, convert it with `sti_font_convert_bytemode()`, deduplicate by CRC, and resize the VC to match the new font metrics.

Risks/study notes: firmware is the real rendering engine, so behavior/debuggability depends heavily on the STI implementation. The font path is nontrivial and globally shared; bugs there can affect all text consoles using the same cooked font object. The `vga_is_gfx`/blanking gating is also global rather than per-device.
