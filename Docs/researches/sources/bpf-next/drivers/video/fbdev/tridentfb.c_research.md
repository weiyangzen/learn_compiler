# Research: sources/bpf-next/drivers/video/fbdev/tridentfb.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/tridentfb.c`
- Purpose: PCI framebuffer driver for multiple Trident TGUI/Blade/Image/Cyber chip families, with per-family accel backends, mode programming, flat-panel handling, DDC probing, panning, and blanking.
- Important symbols/config: `struct tridentfb_par` holds MMIO base, chip ID, panel state, function pointers for accel, and a DDC bit-bang adapter; module params include `mode_option`, `bpp`, `noaccel`, `center`, `stretch`, `fp`, `crt`, `memsize`, `memdiff`, and `nativex`.
- Dependencies: uses VGA indexed/MMIO register programming from `video/vga.h` and Trident-specific register IDs from `video/trident.h`; optional EDID comes from an `i2c-algo-bit` bus driven through VGA CRTC I2C bits.
- Integration role: `trident_pci_probe()` identifies the exact chip family, selects accel callbacks, maps MMIO/VRAM, detects panel/memory size, optionally reads EDID, finds a mode, allocates cmap, and registers the framebuffer.
- Risks: large amounts of hardware magic are encoded as raw register writes; `tridentfb_fix` is a mutable static shared across probes; requested memory regions are not visibly released in `trident_pci_remove()`; the non-module option parser’s `crt` branch sets `fp = 0` rather than `crt = 1`, which looks like a bug.
- Study notes: `tridentfb_set_par()` is the main timing/register path; the accel API is unified by function pointers (`init_accel`, `wait_engine`, `fill_rect`, `copy_rect`, `image_blit`), making family differences easier to trace than the raw register code.
