# Research: sources/bpf-next/drivers/video/fbdev/aty/aty128fb.c

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/aty128fb.c`
- Purpose: PCI fbdev driver for ATI Rage128-family hardware, including mode validation/programming, PLL/FIFO setup, engine init/reset, palette handling, optional PMAC/LVDS backlight support, and suspend/resume.
- Key symbols: `aty128_pci_tbl` maps PCI IDs to `chip_gen`; `struct aty128fb_par` stores CRTC/PLL/FIFO register images and runtime state; `aty128_var_to_crtc()`, `aty128_var_to_pll()`, and `aty128_ddafifo()` form the mode pipeline; `aty128fb_set_par()` programs hardware; `aty128_probe()` maps BARs and optional ROM BIOS timing data.
- Dependencies/integration: depends on PCI/MMIO, `video/aty128.h`, fb core, optional PPC/PMAC hooks, and backlight framework; registers as `pci_driver aty128fb_driver`.
- Risks: many busy-wait/reset loops, BIOS parsing/magic timing fallbacks, non-interlaced-only validation, special-case 24bpp offset math, chip-family-specific LCD/CRT control, and unconventional success/failure flow (`aty128_init()` returns `1`/`0`).
- Study notes: the most useful read path is `probe -> timings -> init -> check_var/set_par`; separate display timing (`crtc`), pixel clock (`pll`), and memory-service (`ddafifo`) concerns before reading PM/backlight code.
