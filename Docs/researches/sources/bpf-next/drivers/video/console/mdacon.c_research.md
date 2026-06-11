# Research: sources/bpf-next/drivers/video/console/mdacon.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/console/mdacon.c`
Purpose: direct hardware text console for MDA/Hercules adapters, including card detection, register programming, cursor management, scrolling, and attribute conversion. It owns a configurable virtual-console range and writes directly to mapped monochrome video RAM.

Important symbols/config: the MDA register helpers (`write_mda_b/w()`), detection/init paths (`mda_detect()`, `mda_initialize()`), attribute helpers (`mda_convert_attr()`, `mdacon_build_attr()`), and `mda_con`. Boot/module configuration comes from `mdacon=` and module params `mda_first_vc` / `mda_last_vc`.

Dependencies/integration role: depends on x86 VGA I/O helpers, VT buffer helpers, direct memory-mapped screen access, and `do_take_over_console()`. It installs itself over a VC slice rather than all consoles by default.

Risks/study notes: probing is invasive by modern standards: it writes test patterns into VRAM and busy-waits on status bits to distinguish card types. Geometry, scanline, and cursor behavior are hardcoded for legacy text hardware, so this code is mostly relevant for ABI/history and low-level console behavior.
