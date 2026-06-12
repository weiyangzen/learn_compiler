# Chunk Research: chunk_e67ae9331820_0001

Source path: `sources/linux/drivers/video/fbdev/sis/init301.c`  
Line range: 1-8163

## Scope

This chunk covers the first 8163 lines of the SiS/XGI CRT2 initialization source. It contains license/header material, bridge-specific constant tables, prototypes for later DDC/OEM helpers, and the first large block of CRT2/LCD/TV/bridge setup logic. The range ends inside `SiS_SetCHTVReg()`, so Chrontel register programming is only partially visible here.

## APIs And Entry Points

Externally visible functions defined in this range include:

- `SiS_UnLockCRT2()` unlocks CRT2 bridge register access, with separate Part1 register bits for pre-315 and 315+ chips and a no-op for `XGI_20`.
- `SiS_GetRatePtr()` chooses a refresh-rate table index for a mode, applying CRT2 output restrictions for LCD, VGA2/RAMDAC, TV, HiVision, YPbPr, and Chrontel/LVDS paths.
- `SiS_DDC2Delay()` implements a register-read busy-wait used throughout bridge/panel timing.
- `SiS_WaitRetrace1()` waits for VGA retrace on the primary status port.
- `SiS_IsDualEdge()` and `SiS_IsVAMode()` expose 315+ LCD/LCDA mode tests based on CR38 and chip revision gates.
- `SiS_SetChrontelGPIO()` configures ACPI GPIO on SiS 630 Chrontel systems.
- `SiS_GetVBInfo()` derives `SiS_Pr->SiS_VBInfo` and `SiS_Pr->SiS_ModeType` from CR30/CR31/CR38, bridge type, mode flags, and CRT2 capability checks.
- `SiS_SetYPbPr()` derives `SiS_Pr->SiS_YPbPr` from bridge output flags and CR38 mode bits.
- `SiS_SetTVMode()` derives `SiS_Pr->SiS_TVMode`, normalizes PAL/NTSC/PAL-M/PAL-N/NTSC-J/overscan/HiVision/YPbPr/aspect flags, and may rewrite `SiS_VBInfo` between HiVision and YPbPr classes.
- `SiS_GetLCDResInfo()` initializes LCD/panel state (`SiS_LCDResInfo`, `SiS_LCDInfo`, panel geometry, panel clock indexes, scaling/pass-through flags, custom panel values).
- `SiS_GetVCLK2Ptr()` selects the CRT2/video-bridge VCLK index for LCD, TV, VGA2, LCDA, LVDS, and Chrontel paths.
- `SiS_GetResInfo()` returns the mode resolution-table index for standard or extended modes.
- `SiS_DisableBridge()` powers down or gates CRT2/video bridge paths and panel/backlight sequencing. Its comment notes it can be called outside a mode-switch context after bridge type detection.

Important static helpers in this range include bridge locking (`SiS_LockCRT2()`), SR11 masking (`SiS_SetRegSR11ANDOR()`), BIOS LCD table lookup (`GetLCDStructPtr661*()`), CRT2 rate filtering (`SiS_AdjustCRT2Rate()`), state save (`SiS_SaveCRT2Info()`), panel delays, retrace waits, bridge presence/status predicates, LCD timing helpers, CRT2 data selection, LVDS descriptor selection, power/EMI/PWD handling, Part1-Part5 register group programming, CRT1 timing modification for slave mode, and CRT2 clock programming.

Several prototypes at lines 366-411 point to definitions outside this chunk or later in the file, including Chrontel helpers, DDC read/write routines, and OEM setting/finalization routines.

## Data Tables And Constants

The top of the chunk defines compile-time behavior flags `SET_EMI`, `SET_PWD`, `COMPAL_HACK`, `COMPAQ_HACK`, and `ASUS_HACK`. These enable special 302LV/ELV EMI/PWD and laptop-specific EMI overrides in the bridge enable path.

Static tables in this range provide hardware programming constants:

- `SiS_YPbPrTable[3][64]` stores Part2 TV timing values for YPbPr modes, including alternate disabled values under `#if 0`.
- `SiS_TVPhase[]` stores four-byte phase words for NTSC, PAL, PAL-M, PAL-N, special 1024, and newer phase variants.
- `SiS_HiTVGroup3_1` and `SiS_HiTVGroup3_2` store Part3 register sets for HD/YPbPr outputs.
- Under `CONFIG_FB_SIS_315`, `SiS_Part2CLVX_1` through `_6` store 301C/302ELV four-tap scaler tables for same-size/upscale/downscale PAL/NTSC/525/750/1080 cases, and `SiS_LCDStruct661[]` provides fallback LCD timing records.
- Under `CONFIG_FB_SIS_300`, `SiS300_TrumpionData` supplies Trumpion LCD controller command blocks.

Most other timing and mode data is accessed through pointers in `struct SiS_Private`, such as mode ID tables, reference index tables, LCD/TV timing tables, panel delay tables, Chrontel VCLK/register tables, and CRT2 Part2 tables.

## Control Flow

The visible initialization flow is table-driven but stateful. The expected caller sequence, inferred from helper dependencies, is:

1. Detect bridge type outside or earlier in the file, then call `SiS_GetVBInfo()` to populate `SiS_VBInfo`, `SiS_ModeType`, and related mode-selection state.
2. For TV-like outputs, call `SiS_SetYPbPr()` and `SiS_SetTVMode()` to normalize TV standard, HiVision/YPbPr mode, aspect, overscan, and clock-divider flags.
3. For LCD/LCDA outputs, call `SiS_GetLCDResInfo()` to derive panel identity, geometry, scaling/pass-through behavior, panel sync, dual-link, VESA timing, LVDS DDA, and panel clock indexes.
4. Use `SiS_GetRatePtr()`, `SiS_GetVCLK2Ptr()`, `SiS_GetCRT2ResInfo()`, `SiS_GetCRT2Ptr()`, `SiS_GetCRT2Data*()`, and `SiS_GetLVDSDesData()` to select mode/timing rows and calculate internal `SiS_Pr` timing fields.
5. Program the bridge by groups: `SiS_SetCRT2ModeRegs()`, `SiS_SetCRT2Offset()`, `SiS_SetCRT2Sync()`, FIFO setup, `SiS_SetGroup1()`, `SiS_SetGroup2()`, `SiS_SetGroup3()`, `SiS_SetGroup4()`, `SiS_SetGroup5()`, and clock programming helpers.
6. Enable or disable the hardware bridge through `SiS_EnableBridge()`/`SiS_DisableBridge()`, which perform panel power/backlight, EMI, PWD, Chrontel, and display on/off sequencing with delays and retrace waits.

The control flow branches heavily on:

- chip family (`ChipType < SIS_315H`, `>= SIS_315H`, `>= SIS_661`, XGI variants),
- configured output (`SetCRT2ToLCD`, `SetCRT2ToLCDA`, `SetCRT2ToTV`, RAMDAC/VGA2, SCART, HiVision, YPbPr),
- bridge capability bits (`VB_SISVB`, `VB_SIS30xBLV`, `VB_SIS30xCLV`, `VB_NoLCD`, `VB_SISLVDS`, `VB_SISTAP4SCALER`, `VB_SISPART4SCALER`, `VB_SISDUALLINK`, `VB_SISEMI`, `VB_SISPWD`),
- panel mode (`DontExpandLCD`, `LCDPass11`, `LCDVESATiming`, `LCDDualLink`, custom panel type),
- mode class (`ModeNo <= 0x13`, extended modes, custom modes, half dot clock, double scan, text/VGA/EGA/bpp classes).

## State Mutated

The chunk writes many fields of `struct SiS_Private`. Key state includes:

- Mode/output flags: `SiS_SetFlag`, `SiS_VBInfo`, `SiS_TVMode`, `SiS_YPbPr`, `SiS_ModeType`.
- LCD/panel identity and geometry: `SiS_LCDResInfo`, `SiS_LCDTypeInfo`, `SiS_LCDInfo`, `PanelXRes`, `PanelYRes`, `PanelHT`, `PanelVT`, `PanelHRS/HRE`, `PanelVRS/VRE`, `PanelVCLKIdx300`, `PanelVCLKIdx315`, `Alternate1600x1200`, `SiS_NeedRomModeData`.
- Timing fields consumed by register programming: `SiS_VGAHDE`, `SiS_VGAVDE`, `SiS_HDE`, `SiS_VDE`, `SiS_VGAHT`, `SiS_VGAVT`, `SiS_HT`, `SiS_VT`, `SiS_RVBHCMAX`, `SiS_RVBHCFACT`, `SiS_RVBHRS`, `SiS_RVBHRS2`, TV coefficients, `SiS_LCDHDES`, `SiS_LCDVDES`.
- Custom CRTC scratch fields: `CHTotal`, `CHDisplay`, `CHBlankStart`, `CHBlankEnd`, `CHSyncStart`, `CHSyncEnd`, `CVTotal`, `CVDisplay`, `CVBlankStart`, `CVBlankEnd`, `CVSyncStart`, `CVSyncEnd`, `CCRT1CRTC`.
- EMI/PWD state on 315 LVDS bridges: `EMI_30..EMI_33`, `HaveEMI`, `HaveEMILCD`, `OverruleEMI`.
- VCLK table entries can be overwritten with BIOS or custom panel clock values at custom indexes.

Hardware state is modified directly through `SiS_SetReg*()` calls against VGA sequencer/CRTC ports and bridge Part1-Part4 ports, plus Chrontel-specific setters. The code also reads PCI config through `sisfb_read_lpc_pci_dword()` and `sisfb_read_nbridge_pci_dword()` for GPIO and FIFO calculations.

## Dependencies

This chunk depends on declarations/macros/tables from:

- `init301.h` for `struct SiS_Private`, register helpers, chip and flag constants, table struct definitions, and function declarations.
- `oem300.h` under `CONFIG_FB_SIS_300`.
- `oem310.h` under `CONFIG_FB_SIS_315`.
- Other source files or later chunks for helpers such as `SiS_GetModeFlag()`, `SiS_GetRefCRTVCLK()`, `SiS_SearchModeID()`, `SiS_GetOffset()`, `SiS_GetColorDepth()`, `SiS_GetFIFOThresholdIndex300()`, `SiS_GetFIFOThresholdB300()`, `SiS_GetLatencyFactor630()`, `SiS_CalcCRRegisters()`, `SiS_CalcLCDACRT1Timing()`, `SiS_DisplayOn/Off()`, `SiS_LoadDAC()`, Chrontel register accessors, and DDC/OEM routines.

Important runtime dependencies include a valid `VirtualRomBase` when `SiS_UseROM`/`SiS_ROMNew` paths are taken, initialized `SiS_Pr` table pointers, valid I/O port base fields, and accurate bridge type flags. Many computations assume table indexes from mode/ref tables are valid.

## Risks And Edge Cases

- The code is highly hardware-state-dependent. Calling order matters because many later helpers assume `SiS_VBInfo`, `SiS_TVMode`, `SiS_LCDInfo`, panel geometry, and timing fields were already populated.
- Several ROM reads use fixed offsets and computed table pointers. Incorrect `SiS_ROMNew`, bad BIOS contents, or invalid offset fields could select bad timing/clock/PWD/EMI values.
- Register writes are conditional on many overlapping chip/bridge flags. Misdetected bridge type can power down panels incorrectly, choose the wrong scaling path, or program unsupported Part2/Part4 registers.
- Busy-wait delay and retrace loops are timing-sensitive. Some waits have watchdogs, but panel power sequencing relies on magic constants and repeated delay loops.
- Arithmetic uses 16-bit and 32-bit intermediates in scaler/FIFO/clock calculations. Very large custom-mode values or inconsistent panel totals could overflow or divide by zero; most values appear expected to come from constrained mode tables.
- Several comments document known BIOS bugs, uncertain bridge behavior, and laptop-specific hacks. The EMI/PWD and TV color paths are especially risky because behavior varies by board, bridge revision, and BIOS.
- Custom mode handling bypasses or substitutes some table lookups, but later paths still depend on mode flags, CRTC scratch fields, and clock fields being initialized consistently.
- Preprocessor coverage matters. `CONFIG_FB_SIS_300`, `CONFIG_FB_SIS_315`, `SET_EMI`, `SET_PWD`, `SIS_CP`, and laptop hack macros produce materially different behavior and may hide uncompiled code paths.

## Unresolved Cross-Chunk References

- `SiS_SetCHTVReg()` starts at line 8146 and is incomplete at line 8163. The visible part computes `resindex` and begins deriving `TVType`; the actual Chrontel table selection and register writes continue in the next chunk.
- DDC prototypes at lines 376-394 are not defined in this range; DDC probing/read/write behavior must be researched in later lines.
- OEM and LCD finalization prototypes at lines 396-408 are not defined here; their integration with the register groups is unresolved in this chunk.
- Chrontel 701x helper prototypes at lines 366-369 are referenced by bridge enable/disable logic, but their definitions are outside this range.
- The higher-level mode-setting orchestrator that calls these group functions is not visible before line 8163, so the exact public mode-init entry path must be resolved in a later chunk.
