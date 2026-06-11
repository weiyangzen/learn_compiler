# Research: sources/bpf-next/drivers/video/fbdev/riva/rivafb.h

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/rivafb.h`
Purpose: shared private header for the RIVA fbdev driver. It defines saved-register containers, I2C channel state, the main per-device `riva_par`, and exported helper prototypes.

Important symbols/configuration:
- VGA register-count constants: `NUM_SEQ_REGS`, `NUM_CRT_REGS`, `NUM_GRC_REGS`, `NUM_ATC_REGS`.
- `struct riva_regs`: legacy VGA state plus `RIVA_HW_STATE ext`.
- `struct riva_i2c_chan`: per-DDC bit-bang bus state.
- `struct riva_par`: full driver-private object containing `RIVA_HW_INST`, palettes, saved states, locks, EDID, CRTC/flat-panel flags, WC cookie, and I2C channels.

Dependencies:
- Linux fb/i2c headers and `video/vga.h`.
- `riva_hw.h` for the hardware ABI.

Integration role:
- Shared state definition used across `fbdev.c`, `nv_driver.c`, and `rivafb-i2c.c`.
- Exposes setup/query helpers implemented elsewhere in the subset.

Risks:
- `EDID` ownership is ambiguous in the type itself; callers store both borrowed and allocated pointers in the same field.
- `riva_par` centralizes many mutable fields with limited locking beyond `open_lock`.
- `wc_cookie` is stored as `int`, reflecting API coupling to platform write-combining helpers.

Study notes:
- This struct is the glue object for the whole RIVA stack; nearly every function in the driver begins by pulling `struct riva_par *par = info->par`.
