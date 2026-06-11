# Research: sources/bpf-next/drivers/media/i2c/tda1997x_regs.h

Source group: `group-002151-684bf214daf1`
Grouped report: `Docs/researches/groups/group-002151-684bf214daf1_research.md`

## `sources/bpf-next/drivers/media/i2c/tda1997x_regs.h`
Purpose: Register and bitfield definitions for the TDA1997x HDMI receiver family, including page-based address regions for general control, HDMI packets, extra debug/control, audio, EDID/HPD, NV config, and CEC-side registers.

Important symbols/configuration: Defines the paged register namespace (`REG_*`), timing masks such as `MASK_VPER`, `MASK_HPER`, `MASK_HSWIDTH`, HPD/EDID controls, interrupt top-level and per-block flag/mask bits, audio output format fields, video formatter selectors (`OF_FMT_*`), CSC/VHREF controls, and infoframe buffer base addresses like `AVI_IF`, `SPD_IF`, and `AUD_IF`.

Dependencies: Consumed by `tda1997x.c`. The page model is visible in the address layout and is paired with the driver’s `tda1997x_setpage`/`io_read`/`io_write` helpers.

Integration role: Encodes the hardware ABI needed for timing measurement, interrupt handling, HPD toggling, CSC/formatter setup, audio layout programming, and EDID RAM access. The driver’s runtime decisions are mostly thin wrappers over these constants.

Risks: Because the chip uses page switching, these constants alone are not safe without the page-locking discipline in the driver. The header includes multiple loosely related blocks (video, audio, HDCP, CEC, NV config), so accidental cross-page misuse is easy. Some masks are overloaded status/control fields rather than typed enums, making misuse plausible during maintenance.

Study notes: The most valuable clusters are page `0x00` for runtime state and interrupts, page `0x20/0x21` for EDID/HPD, and page `0x12/0x13/0x14` for HDMI/audio/control tuning. Reading this together with `tda1997x_core_init` makes the initialization sequence much easier to follow.
