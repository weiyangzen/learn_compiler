## `sources/bpf-next/drivers/video/fbdev/sis/init301.c`

Partial view of a large SiS/XGI framebuffer CRT2/video-bridge initialization file. This chunk covers early data tables and much of the CRT2/LCD/TV bridge setup path for SiS 300/315-family chips, including LVDS, TMDS/SiS 30x bridges, Chrontel TV encoders, YPbPr/HiVision TV output, panel scaling, clock selection, timing calculation, bridge enable/disable, and register programming groups 1-5.

**Purpose and Role**

This file is hardware bring-up code for the secondary display path, “CRT2”, in the SiS framebuffer driver. It translates current mode, bridge type, chip generation, BIOS/ROM panel data, and requested output target into register writes across VGA sequencer/CRTC ports and SiS bridge Part1-Part4 ports. The code is deeply table-driven but contains many chipset-, bridge-, BIOS-, and OEM-specific branches.

It integrates with the broader driver through `struct SiS_Private`, which carries detected chip/bridge state, mode tables, panel characteristics, ROM pointers, port addresses, custom-mode data, and register helper callbacks/macros.

**Important Configuration and Compile-Time Gates**

Key compile-time switches visible here:

- `CONFIG_FB_SIS_300`: enables SiS 300-series paths, old LVDS/Trumpion handling, OEM 300 includes, FIFO logic for 300/630/730, and older BIOS workarounds.
- `CONFIG_FB_SIS_315`: enables SiS 315/330/661+ paths, OEM 310 includes, Chrontel 701x helpers, CLV/ELV scaler tables, newer LCD structures, EMI/PWD handling, and 315+ bridge logic.
- `SET_EMI`: enables EMI register programming for 302LV/ELV-style bridges.
- `SET_PWD`: enables PWD programming for some 301/302LV setups.
- `COMPAL_HACK`, `COMPAQ_HACK`, `ASUS_HACK`: hard-coded OEM panel/EMI behavior.
- `SIS_CP`: optional custom code hooks in Group3 setup.

The file includes `init301.h`, plus `oem300.h` and/or `oem310.h` depending on build config.

**Important Data Tables**

Visible static tables encode hardware timing/register programming data:

- `SiS_YPbPrTable[3][64]`: timing/register sequences for YPbPr modes, apparently 525i/525p/750p variants.
- `SiS_TVPhase[]`: phase constants for NTSC, PAL, PAL-M/N, special NTSC/PAL variants, and newer “phase2” variants.
- `SiS_HiTVGroup3_1`, `SiS_HiTVGroup3_2`: Part3 register blocks for higher-definition TV/YPbPr variants.
- `SiS_Part2CLVX_1` through `_6`: 315-only four-tap scaler coefficient blocks for 301C/302ELV extended Part2 TV registers. Selected by scaling relationship and TV standard/mode.
- `SiS_LCDStruct661[]`: fallback/new BIOS LCD timing structure for 661-era panels, with packed fields for panel type, CR37, H/V display, totals, sync, clock, and indices.
- `SiS300_TrumpionData[14][80]`: 300-series Trumpion LCD controller programming blocks.

These tables are raw register payloads; maintaining index/field alignment is critical.

**Important Symbols and Flows**

Core public or externally relevant functions in this chunk:

- `SiS_UnLockCRT2()` / `SiS_LockCRT2()`: manipulate bridge lock bits, with XGI_20 bypass and different Part1 registers for pre/post-315 chips.
- `SiS_GetRatePtr()`: selects a refresh-rate table index, considering CRT2 output type, LCD constraints, slave mode, mode type, and supported-output flags.
- `SiS_GetVBInfo()`: builds `SiS_Pr->SiS_VBInfo` from CR30/CR31/CR38 and detected bridge/chip capabilities. This is a central routing step for CRT2 target selection.
- `SiS_SetYPbPr()` and `SiS_SetTVMode()`: derive normalized YPbPr/TV mode flags from registers, output type, ROM options, PAL/NTSC variants, overscan, aspect ratio, and HiVision/YPbPr translation.
- `SiS_GetLCDResInfo()`: derives panel resolution/type, scaling policy, pass-through behavior, dual-link, panel timing, clocks, and VESA timing flags.
- `SiS_GetVCLK2Ptr()`: selects CRT2/bridge clock index based on LCD/TV/RAMDAC output, panel mode, pass-through scaling, Chrontel TV mode, and chip generation.
- `SiS_DisableBridge()` / `SiS_EnableBridge()`: large state-machine style routines for bridge power/display sequencing, panel delays, backlight-ish controls, EMI/PWD handling, and Chrontel behavior.
- `SiS_SetGroup1()` through `SiS_SetGroup5()`: program bridge register groups. Group1 handles CRT2 CRTC/panel link setup, Group2 TV/LCD timing and scaling, Group3 TV encoder-ish data, Group4 bridge clock/scaling/dual-link/linebuffer, Group5 DAC load for some VGA modes.
- `SiS_ModCRT1CRTC()`: modifies CRT1 CRTC when CRT2 operates in slave/LVDS-style modes.

Important helpers:

- Delay/retrace: `SiS_DDC2Delay`, `SiS_GenericDelay`, `SiS_PanelDelay`, `SiS_WaitRetrace1`, `SiS_WaitRetrace2`, `SiS_WaitVBRetrace`.
- Bridge/status checks: `SiS_CRT2IsLCD`, `SiS_IsDualEdge`, `SiS_IsVAMode`, `SiS_IsDualLink`, `SiS_HaveBridge`, `SiS_BridgeIsEnabled`, `SiS_BridgeInSlavemode`.
- LCD/BIOS pointers: `GetLCDStructPtr661`, `GetLCDStructPtr661_2`, `SiS_GetLCDInfoBIOS`.
- Timing calculation: `SiS_GetCRT2ResInfo`, `SiS_GetCRT2Ptr`, `SiS_GetRAMDAC2DATA`, `SiS_CalcPanelLinkTiming`, `SiS_GetCRT2DataLVDS`, `SiS_GetCRT2Data301`, `SiS_GetLVDSDesData`.

**Dependencies**

This code depends heavily on definitions and tables outside the visible chunk:

- Register access helpers/macros: `SiS_SetReg`, `SiS_GetReg`, `SiS_SetRegAND`, `SiS_SetRegOR`, `SiS_SetRegANDOR`, `SiS_GetRegByte`, `SiS_SetRegByte`, etc.
- Hardware constants and flags: `SetCRT2ToLCD`, `SetCRT2ToTV`, `VB_SISVB`, `VB_SIS30xBLV`, `Panel_...`, `TVSet...`, `SIS_RI_...`, `ModeVGA`, `HalfDCLK`, `LCDPass11`, `LCDDualLink`, and many chip IDs.
- `struct SiS_Private` fields and embedded mode/timing tables.
- BIOS ROM access through `VirtualRomBase`, `SISGETROMW()`, `SiS_ROMNew`, `SiS_UseROM`.
- PCI helpers such as `sisfb_read_lpc_pci_dword()` and `sisfb_read_nbridge_pci_dword()`.
- Chrontel helpers such as `SiS_SetCH700x`, `SiS_GetCH701x`, `SiS_SetCH701x`, `SiS_Chrontel701xBLOff`, `SiS_Chrontel701xBLOn`, some only prototyped or called later.
- Timing calculators such as `SiS_CalcCRRegisters()` and `SiS_CalcLCDACRT1Timing()`.

**Risks and Maintenance Notes**

This is highly stateful hardware code. Most functions mutate `SiS_Pr` and hardware registers directly; ordering is significant, especially in bridge enable/disable and panel power sequencing.

Important risks:

- Many branches rely on exact bit meanings in CR/SR/Part registers; small changes can regress specific chip/bridge/OEM combinations.
- ROM-derived pointers and packed table offsets are used with limited local validation; invalid BIOS data can redirect timing reads.
- Several comments document BIOS bugs or machine-specific behavior; “cleanup” could break known hardware.
- Delay loops are register-read busy waits, not time-calibrated sleeps. Behavior may depend on I/O timing.
- Scaling and timing logic mixes panel native timing, CRT1 timing, custom modes, DOS modes, and pass-through flags. Incorrect flag combinations can produce blank output or unsafe panel timings.
- Hard-coded OEM hacks (`CUT_COMPAQ1280`, `CUT_CLEVO1400`, `CUT_COMPAL1400_2`, `CUT_ASUSA2H_2`, etc.) suggest many empirically derived values.
- Some code intentionally imitates BIOS bugs, which is fragile but may be required for compatibility.
- Several functions are compiled only under one chip-family config, so cross-config build coverage matters.

**Study Notes**

Read this file as a mode-setting pipeline:

1. Detect/derive bridge target and mode flags: `SiS_GetVBInfo`, `SiS_SetYPbPr`, `SiS_SetTVMode`, `SiS_GetLCDResInfo`.
2. Select refresh and clocks: `SiS_GetRatePtr`, `SiS_GetVCLK2Ptr`, `SiS_SetCRT2ECLK`, `SiS_SetCRT2VCLK`.
3. Calculate CRT2 geometry: `SiS_GetCRT2ResInfo`, `SiS_GetCRT2Data`, `SiS_GetLVDSDesData`.
4. Program bridge groups: `SiS_SetCRT2ModeRegs`, `SiS_SetGroup1`, `SiS_SetGroup2`, `SiS_SetGroup3`, `SiS_SetGroup4`, `SiS_SetGroup5`.
5. Sequence bridge/panel power: `SiS_DisableBridge`, `SiS_EnableBridge`.

For compiler or ABI-oriented study, this chunk is useful as an example of dense preprocessor-conditioned C with large static data tables, packed hardware constants, pointer arithmetic into ROM blobs, and extensive register side effects. It is not algorithmically abstract; correctness depends on preserving exact integer widths, unsigned arithmetic behavior, table layout, and conditional compilation boundaries.
