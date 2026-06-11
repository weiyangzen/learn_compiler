## `sources/bpf-next/drivers/video/fbdev/sis/init301.c` chunk

**Purpose:** This chunk implements late CRT2/video-bridge setup for SiS framebuffer hardware, focused on Chrontel TV/LCD encoder programming, CRT2 group orchestration, LCD backlight control, bit-banged DDC/I2C access, and OEM-specific timing/compensation register programming for SiS 300 and 315-family chipsets.

**Important symbols and behavior:**

- `SiS_SetCRT2Group()` is the central integration routine in this chunk. It:
  - searches/derives mode IDs and refresh table index,
  - unlocks CRT2,
  - saves CRT2 info,
  - gathers CRT2/LVDS data,
  - programs register groups 1-5 depending on bridge type,
  - applies Chrontel TV/LCD setup when no SiS video bridge is used,
  - applies OEM settings for 300/315/661 paths,
  - enables the bridge, turns display on, and locks CRT2 again.
- Chrontel 7005/7019 handling is split by `SiS_IF_DEF_CH70xx`:
  - `1`: CH700x TV encoder path, mostly guarded by `CONFIG_FB_SIS_300`.
  - `2`: CH701x LCD/TV encoder path, mostly guarded by `CONFIG_FB_SIS_315`.
- `SiS_SetCH700x()`, `SiS_GetCH700x()`, `SiS_SetCH701x()`, `SiS_GetCH701x()`, `SiS_SetCH70xxANDOR()` provide register access over DDC/I2C.
- `SiS_Chrontel701xBLOn()` / `SiS_Chrontel701xBLOff()` and `SiS_SiS30xBLOn()` / `SiS_SiS30xBLOff()` control LCD backlight for Chrontel 7019 and SiS30xLV paths.
- `SiS_HandleDDC()` is the exported/private DDC entry point. It supports probe and EDID-like reads for adapter numbers `0..2` and DDC data types `0..4`.
- OEM helpers such as `SetDelayComp()`, `SetDelayComp661()`, `SetAntiFlicker()`, `SetEdgeEnhance()`, `SetYFilter()`, `SetPhaseIncr()`, `SiS_OEM310Setting()`, `SiS_OEM661Setting()`, and `SiS_OEM300Setting()` apply BIOS/table/custom-machine-specific tuning.

**Configuration and compile-time gates:**

- `CONFIG_FB_SIS_300` enables SiS 300-family Chrontel 700x and OEM 300 paths.
- `CONFIG_FB_SIS_315` enables SiS 315/330-family Chrontel 701x, OEM 310/661, and LCD finalize paths.
- `SIS_CP` conditionally emits copy-protection or macrovision-related blocks/macros.
- `SET_EMI` appears in a disabled/optional EMI register path.

**Dependencies visible in the chunk:**

- Heavy dependence on `struct SiS_Private` state: chip type, bridge type, TV mode flags, LCD panel info, ROM base, custom board type, DDC state, register port addresses, backup register state, and mode tables.
- Uses low-level register helpers: `SiS_SetReg`, `SiS_GetReg`, `SiS_SetRegAND`, `SiS_SetRegOR`, `SiS_SetRegANDOR`, `SiS_SetRegSR11ANDOR`, `SiS_GetRegByte`.
- Uses timing/delay helpers: `SiS_DDC2Delay`, `SiS_LongDelay`, `SiS_GenericDelay`, `SiS_WaitRetrace1`, `SiS_WaitVBRetrace`.
- Uses many external tables/macros/constants not defined in this chunk: TV/LCD compensation tables, Chrontel tables, panel enums, TV mode flags, bridge flags, chip IDs, mode flags, ROM access macro `SISGETROMW`.

**Integration role:**

This code sits at the hardware-programming boundary of the framebuffer driver. Higher-level mode selection feeds `ModeNo`, mode table indices, refresh data, bridge flags, and panel/TV state into this layer. This layer translates those into direct VGA sequencer/CRTC/bridge/Chrontel register writes, including I2C transactions for external encoder chips.

**Risks and fragile areas:**

- Many register values are magic constants with hardware-specific comments but little abstraction. Changing them requires datasheet or hardware validation.
- Several flows depend on BIOS ROM pointer validity and table layout. Bad ROM data or wrong `SiS_ROMNew`/chip classification can lead to wrong timing writes.
- DDC/I2C is bit-banged with retry loops and `0xFFFF` error sentinels. Callers must preserve that convention.
- `SiS_SetCH70xxANDOR()` reads a register, masks it, then writes it back; failed reads return `0xFFFF`, which can collapse into unintended byte values after masking.
- Backlight and panel power sequencing includes chip-specific delays and ordering. Reordering can cause blank panels or unstable LVDS.
- Many paths are conditional on `LowModeTests`; behavior differs significantly depending on that flag.
- OEM custom-type branches hard-code machine-specific behavior, especially for ASUS, Compaq, Clevo, and Barco panels.
- Some comments explicitly mark uncertainty, such as undefined bits, possible macrovision registers, and questionable BIOS/datasheet behavior.

**Study notes:**

- Start with `SiS_SetCRT2Group()` to understand the mode-set lifecycle and where each helper plugs in.
- Then trace by output type:
  - TV through SiS bridge: OEM TV delay, flicker, phase, Y-filter, edge-enhance helpers.
  - TV through Chrontel: `SiS_SetCHTVReg()` path and CH700x/CH701x register access.
  - LCD/LVDS: `SiS_GetLVDSDesData()`, `SiS_SetCH701xForLCD()`, `SiS_FinalizeLCD()`, delay compensation.
  - DDC/EDID: `SiS_HandleDDC()` down through `SiS_InitDDCRegs()` and generic I2C helpers.
- Treat `SiS_Private` as the main implicit interface. Most decisions are encoded as flags in that struct rather than function parameters.
- For ABI/binary-tooling relevance, this chunk is dominated by memory-mapped/port I/O side effects and BIOS ROM table reads; static analysis should track register write sequences, ROM offsets, and table index calculations carefully.
