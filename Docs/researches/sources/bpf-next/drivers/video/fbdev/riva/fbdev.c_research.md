# Research: sources/bpf-next/drivers/video/fbdev/riva/fbdev.c

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/fbdev.c`
Purpose: main Linux `fbdev` PCI driver for RIVA/TNT/GeForce-era NVIDIA chips. It owns device discovery, MMIO/VRAM mapping, mode validation/programming, fb ops, cursor, palette, optional backlight, and EDID-driven defaults.

Important symbols/configuration:
- `rivafb_pci_tbl`: supported PCI IDs.
- Module/boot parameters: `flatpanel`, `forceCRTC`, `noaccel`, `nomtrr`, `backlight`, `strictmode`, `mode_option`.
- Core state templates: `rivafb_fix`, `rivafb_default_var`, `reg_template`.
- `riva_fb_ops`: fb callbacks wired into the kernel.
- Mode/state path: `rivafb_check_var()` -> `rivafb_set_par()` -> `riva_load_video_mode()` -> `CalcStateExt()`/`riva_load_state()`.
- Accel hooks: `rivafb_fillrect`, `rivafb_copyarea`, `rivafb_imageblit`, `rivafb_cursor`.

Dependencies:
- Linux fb/pci/backlight/aperture APIs.
- Private RIVA support from `rivafb.h`, `riva_hw.h`, `nvreg.h`.
- External helpers defined elsewhere in this subset: `riva_common_setup`, `riva_get_memlen`, `riva_get_maxdclk`, `CalcStateExt`, I2C helpers.
- Optional OF and PowerMac backlight paths via config guards.

Integration role:
- Top-level orchestrator for the RIVA stack: probe maps BARs, initializes `struct riva_par`, calls `riva_common_setup()`, fetches EDID, derives defaults, registers the framebuffer, and tears everything down on remove.
- Bridges generic fbcon/fbdev operations to architecture-specific MMIO/FIFO programming exposed by `RIVA_HW_INST`.

Risks:
- Heavy use of raw MMIO/VGA register sequencing and magic offsets; correctness depends on exact chipset behavior.
- `rivafb_pan_display()` adds `xoffset` directly to a byte address expression; `xoffset` is in pixels, so this is an apparent unit-mismatch risk.
- `rivafb_default_var` is a global mutable template updated from EDID, so multi-device behavior is stateful.
- EDID ownership is mixed: OF path stores a property pointer, while I2C path allocates memory; remove path conditionally `kfree`s `par->EDID`, which is unsafe if the OF-backed pointer is later freed through the I2C-enabled cleanup path.
- Flat-panel mode setup duplicates the `pixel`/`scale` enable block in `riva_load_video_mode()`.

Study notes:
- Read this together with `riva_hw.c` and `riva_hw.h`; this file is policy/control flow, while `riva_hw.c` is the low-level hardware contract.
- The save/load split is important: `riva_save_state()` captures legacy VGA + extended state, then `riva_load_state()` restores both.
