# Research: sources/bpf-next/drivers/video/fbdev/asiliantfb.c

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

## `sources/bpf-next/drivers/video/fbdev/asiliantfb.c`
Purpose: PCI framebuffer driver for the Asiliant/Chips 69000 family. It directly programs MMIO-indexed VGA-compatible register banks, computes the display PLL, initializes chipset state, and registers a basic fbdev interface.

Important symbols/configuration:
- MMIO register access is wrapped through `mm_write_*` helpers and `mmio_base`, targeting XR/FR/CR/GR/SR/AR indexed register spaces.
- `asiliant_calc_dclk2()` computes PLL `m/n/div` values from `pixclock` without `long long` heavy math in the hot path.
- `asiliant_set_timing()` maps `fb_var_screeninfo` timings into CRT/frame registers and switches between LCD/CRT framing for one specific `640x480@39722` case.
- `asiliantfb_check_var()` validates pixel clock range, forces virtual size to visible size, and normalizes color channel layout for 8/16/24bpp.
- `asiliantfb_set_par()` selects pixel pipeline mode and blitter mode based on bpp, writes PLL values, updates `fix.line_length`/`fix.visual`, and programs timing registers.
- Static init tables `chips_init_sr/gr/ar/cr/fr/xr[]` provide a large hardcoded hardware bootstrap used by `chips_hw_init()`.

Dependencies:
- PCI + aperture helpers for device ownership, raw MMIO via `ioremap`, and direct PCI config writes.
- Minimal fbdev integration: basic `fb_ops`, colormap allocation, pseudo-palette for truecolor.

Integration role:
- Registered as a PCI driver for `PCI_VENDOR_ID_CT` / `PCI_DEVICE_ID_CT_69000`.
- Probe flow is simple: reserve BAR0, allocate `fb_info`, map 8 MB MMIO/framebuffer space, poke PCI config, initialize fbdev state, register framebuffer, then initialize hardware.

Risks:
- Very hardware-specific and table-driven; the correctness of many magic register values depends on undocumented or hard-to-find chipset behavior.
- `asiliantfb_check_var()` only meaningfully handles 8/16/24bpp; unsupported layouts fail, and virtual resolution/panning are effectively disabled by forcing virtual == visible.
- `asiliant_set_timing()` has a hardcoded LCD special case and otherwise blunt CRT path selection, which suggests narrow tested coverage.
- The driver maps a fixed `0x800000` region regardless of actual BAR length and uses direct PCI config writes like `pci_write_config_dword(dp, 4, 0x02800083)`, so portability/safety assumptions are limited.

Study notes:
- Read this as a direct-register legacy driver, not one using shared VGA/SVGA helpers.
- The critical pieces are the PLL computation in `asiliant_calc_dclk2()`, the register bootstrap tables, and the color-mode switch in `asiliantfb_set_par()`.
