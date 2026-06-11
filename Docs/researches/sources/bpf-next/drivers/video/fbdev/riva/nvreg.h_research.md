# Research: sources/bpf-next/drivers/video/fbdev/riva/nvreg.h

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/nvreg.h`
Purpose: legacy register/mask macro layer for NVIDIA hardware. It provides bitfield helpers plus a DSL-like set of `DEVICE_*`, `PDAC_*`, `PFB_*`, `PMC_*`, etc. macros.

Important symbols/configuration:
- Bitfield helpers: `BITMASK`, `MASKEXPAND`, `SetBF`, `GetBF`, `MaskAndSetBF`.
- Device macro families for typed register access and symbolic mask/value construction.
- Legacy VGA helper macros like `CRTC_Write`, `SR_Read`.

Dependencies:
- Assumes `nvCONTROL`, `ErrorF`, `outb/inb`, and register-name macros exist in the surrounding build environment.

Integration role:
- Included by RIVA driver code, but most of the active Linux driver path in this subset uses the simpler `NV_RD32/NV_WR32` macros from `riva_hw.h`.
- Still relevant for `SetBF`/`GetBF` use in mode programming.

Risks:
- Contains obvious legacy leftovers/defects: duplicated `PMC_*` block and typo `PTIEMR` in `PTIMER_Val`.
- Many macros depend on identifiers not defined in this subset, suggesting partial carryover from XFree86 sources.
- Because it is macro-heavy, misuse produces hard-to-debug compile or logic failures.

Study notes:
- For this kernel driver, the most important exported behavior is the bitfield helper family consumed by `fbdev.c`.
