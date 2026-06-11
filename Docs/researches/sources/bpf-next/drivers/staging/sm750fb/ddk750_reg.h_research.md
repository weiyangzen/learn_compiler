# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_reg.h

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_reg.h`
- Purpose: central MMIO register map for Silicon Motion SM750/SM750LE display hardware. It defines register offsets plus bitfield masks/shifts for system control, clocks/PLLs, GPIO, interrupts, panel/CRT display pipes, video/alpha overlays, cursor, CSC, I2C, capture engines, DMA, and some SM750LE-only registers.
- Important symbols/configuration: `SYSTEM_CTRL`, `MISC_CTRL`, `GPIO_*`, `PANEL_*`, `CRT_*`, `CSC_*`, `I2C_*`, `ZV0_*`, `ZV1_*`, `DMA_*`, `DE_STATE1/2`, `DISPLAY_CONTROL_750LE`. `VALIDATION_CHIP` changes several PLL/clock definitions and some CRT expansion fields. The header also duplicates default I2C GPIO constants and adds SM750LE-specific GPIO register addresses.
- Dependencies: relies on `BIT()` and consumers that implement `peek32/poke32`; used by low-level init, software I2C, blanking, panning, accel reset, and likely DDK helpers.
- Integration role: this is the ABI contract between driver code and hardware. `sm750_hw.c` and `ddk750_swi2c.c` directly consume many of these macros.
- Risks: conditional macros change register semantics by build flag; some registers share offsets with alternate meanings (`I2C_STATUS`/`I2C_RESET`), so wrong access mode is easy; legacy aliases remain (`PANEL_HWC_COLOR_*` “Old Definitions”), increasing maintenance ambiguity; many fields are raw numeric masks with no helper accessors, so call sites can accidentally OR without clearing first.
- Study notes: read this by subsystem rather than top-to-bottom. Group the panel/CRT timing registers with `hw_sm750_crtc_set_mode()`, GPIO/I2C with `ddk750_swi2c.c`, and DE status bits with `hw_sm750*_de_wait()`.
