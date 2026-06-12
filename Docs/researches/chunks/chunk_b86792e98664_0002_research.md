# Chunk Research: chunk_b86792e98664_0002

Source path: `sources/linux/drivers/video/fbdev/sis/init301.c`
Line range: 8164-11379

## Scope

This chunk begins inside `SiS_SetCHTVReg()` and ends at the close of the SiS 300-series OEM helper block. It covers Chrontel TV encoder programming, 315-series Chrontel 7019 LCD/TV power sequencing, the main exported CRT2 setup orchestrator `SiS_SetCRT2Group()`, SiS30xLV backlight control, software I2C/DDC and Chrontel register access, 315/330/661 OEM timing/filter helpers, old-ROM LVDS finalization, and 300-series OEM LCD/TV adjustment helpers.

Most code in this range directly mutates VGA sequencer/CRTC registers, SiS bridge Part1/Part2/Part4 registers, Chrontel 700x/701x I2C registers, and cached fields in `struct SiS_Private`. Behavior is heavily gated by compile-time `CONFIG_FB_SIS_300`, `CONFIG_FB_SIS_315`, `SIS_CP`, and `SET_EMI`.

## APIs And Entry Points

- `SiS_SetCRT2Group(struct SiS_Private *SiS_Pr, unsigned short ModeNo)` is the main visible entry point. It locates mode data, computes refresh/data pointers, programs CRT2 register groups, applies LVDS/Chrontel/OEM special cases, enables the bridge/display, and returns `true`.
- `SiS_SiS30xBLOn()` and `SiS_SiS30xBLOff()` are exported SiS30xLV backlight controls declared in `init301.h`.
- Under `CONFIG_FB_SIS_315`, `SiS_Chrontel701xBLOn()` and `SiS_Chrontel701xBLOff()` are exported Chrontel 7019 panel backlight controls. Static companions in this chunk handle CH7019 LVDS setup, datapath resets, TV enable/disable, VSYNC toggling, PLL retry, and panel power sequencing.
- Chrontel register APIs include exported `SiS_SetCH700x()`, `SiS_SetCH701x()`, `SiS_GetCH700x()`, `SiS_GetCH701x()`, and `SiS_SetCH70xxANDOR()`, plus static dispatchers and low-level transfer helpers.
- DDC APIs include exported `SiS_HandleDDC()` and `SiS_ReadDDC1Bit()`. Static helpers initialize DDC routing, probe DDC device types, read EDID/VDIF blocks, send ACK/NACK, and bit-bang I2C start/stop/read/write operations.
- OEM helper entry points are static: `SiS_OEM310Setting()` and `SiS_OEM661Setting()` are called by `SiS_SetCRT2Group()` for 315+ chips; `SiS_OEM300Setting()` is called for pre-315 chips when enabled by ROM/OEM flags.

## Control Flow

The visible tail of `SiS_SetCHTVReg()` maps TV mode state to a Chrontel register table: NTSC/PAL underscan/overscan, PAL-M, PAL-N, and SOPAL. For CH700x (`SiS_IF_DEF_CH70xx == 1`, 300-series build), it refuses `resindex > 5`, writes mode/position/filter registers, sets PAL/NTSC current and black level, and applies NTSC/PAL FSCI, loop-filter, and ACIV rules. For CH701x (315-series build), it refuses `resindex > 6`, writes the larger CH7019 register set, adjusts NTSC-J fields, and toggles register `0x21` bit 1 for PAL-N/NTSC-J.

The CH7019 LCD path uses several small staged routines. `SiS_SetCH701xForLCD()` selects a hard-coded register table by chip (`SIS_740` vs others) and panel resolution, skips programming if registers already match, writes CH7019 LVDS timing/power registers, runs `SiS_ChrontelPowerSequencing()`, and applies extra SIS_740 Part1/CH7019 adjustments. `SiS_ChrontelDoSomething1()` selects TV/LVDS datapaths, resets the datapath, retries PLL setup through `SiS_ChrontelDoSomething2()`, and powers the panel through `SiS_ChrontelDoSomething3()`. `SiS_Chrontel701xOn()` enables TV output mode, with special handling for YPbPr/SCART and SIS_740 VSYNC reset.

`SiS_SetCRT2Group()` is the central mode-set sequence. It sets `ProgrammingCRT2`, resolves `ModeIdIndex`, sets `SiS_SelectCRT2Rate`, unlocks CRT2, obtains `RefreshRateTableIndex`, saves CRT2 info, optionally disables the bridge and writes CRT2 mode registers for `LowModeTests`, and exits early if `DisableCRT2Display` is set. Otherwise it computes CRT2 timing data, initializes LVDS descriptor data when needed, writes Group1 through Group5 registers for SiS video bridges, or for non-SiS bridges writes sync, modifies CRT1 CRTC, sets ECLK, and invokes Chrontel/LCD programming. It then applies 300-series or 315/661 OEM adjustments, enables the bridge, turns the display on, performs CH700x LCD-vs-TV disabling, and relocks CRT2 when appropriate.

DDC and Chrontel I2C control share the same bit-banged primitives. Public Chrontel accessors set `SiS_DDC_Index`, `SiS_DDC_Data`, `SiS_DDC_Clk`, negative masks, and device address, then call retry loops that issue I2C start, write device/register/data bytes, or restart for reads. CH700x access can fall back from SR index `0x11` data/clock bits to index `0x0a` if initial access fails before `SiS_ChrontelInit` is set.

`SiS_HandleDDC()` validates adapter and DDC type, routes the DDC pins with `SiS_InitDDCRegs()`, temporarily enables VGA access/display timing where needed, waits retraces, then either probes supported DDC device addresses or reads a DDC block. EDID reads validate checksum and, for DDC type 1, optionally reject CRT/LCD port mixups based on EDID input type and `DDCPortMixup`.

The 315/330 OEM path computes delay compensation from ROM, chipset defaults, bridge type, panel type, custom PCI/OEM identifiers, user/detected PDC values, and TV mode. It then programs Part1 registers `0x2d`, `0x35`, or `0x20`. TV-specific helpers set anti-flicker, edge enhancement, Y filters, and phase increments from ROM tables or internal tables. Newer 661/XGI paths use `SetDelayComp661()`, `SetCRT2SyncDither661()`, and `SetPanelParms661()` to handle new ROM LCD structures, RGB18 dithering/sync bits, and LVDS high/low panel parameters.

`SiS_FinalizeLCD()` is an old-ROM LVDS cleanup path. It bails for non-LVDS, new ROMs, custom panels, custom modes, and selected OEM machines; otherwise it applies panel-specific Part4/Part1/Part2 adjustments, restores backup Part1 registers for matching modes, or writes hard-coded expansion/centering defaults for 1024x768/1400x1050 cases.

The 300-series OEM path resolves an OEM mode table index with `SiS_SearchVBModeID()`, optionally computes LCD delay through `GetOEMLCDPtr()` and ROM/internal tables, and applies TV delay, flicker, phase, and Y-filter settings for TV output. `SetOEMLCDData()` is intentionally empty because its body is inside `#if 0`.

## State And Data Effects

- `SiS_Pr->SiS_SetFlag` is modified by `SiS_SetCRT2Group()` and temporarily by `SiS_SetCRT2ECLK()` outside the start of this chunk. `ProgrammingCRT2`, `LowModeTests`, `SetDOSMode`, and `LCDVESATiming` drive major branches.
- Mode, panel, bridge, and TV state come from `SiS_VBInfo`, `SiS_VBType`, `SiS_TVMode`, `SiS_LCDInfo`, `SiS_LCDResInfo`, `SiS_CustomT`, `UseCustomMode`, `SiS_ROMNew`, `SiS_UseROM`, `SiS_UseOEM`, `PDC`, `PDCA`, `LVDSHL`, `PanelXRes`, `PanelYRes`, `SiS_ModeType`, `SiS_VGAVDE`, and ROM bytes under `VirtualRomBase`.
- Register side effects are extensive: VGA SR/CR registers through `SiS_P3c4`/`SiS_P3d4`, bridge Part1/Part2/Part4 registers, CH700x/CH701x I2C registers, and DDC GPIO-like register bits.
- DDC/Chrontel helpers mutate shared I2C routing fields in `SiS_Private`: `SiS_DDC_DeviceAddr`, `SiS_DDC_ReadAddr`, `SiS_DDC_SecAddr`, `SiS_DDC_Port`, `SiS_DDC_Index`, `SiS_DDC_Data`, `SiS_DDC_Clk`, `SiS_DDC_NData`, `SiS_DDC_NClk`, and `SiS_ChrontelInit`.
- Backlight and power routines alter CH7019 registers `0x66`, `0x76`, `0x49`, `0x47`, `0x48`, `0x61`, `0x63`, `0x64`, `0x73`, `0x78`, and related panel/PLL registers.
- DDC reads fill the caller-provided `buffer` with up to 256 bytes and return either a checksum-like status, supported DDC flags, `0xFFFF` for failure, or `0xFFFE` for detected port mixup.

## Dependencies

- Earlier chunks define the beginning of `SiS_SetCHTVReg()`, `SiS_SetCRT2ECLK()`, CRT2 data computation, Group1-Group5 programming, CRT1 modification, bridge enable/disable, mode searching, mode tables, and many helper predicates.
- Later/other-file declarations in `init301.h`, `sis.h`, and surrounding code expose `SiS_SetCRT2Group()`, backlight APIs, and `SiS_HandleDDC()` to `init.c` and `sis_main.c`.
- The chunk depends on large static data tables not defined here or not fully visible here: Chrontel TV register tables, LCD/TV delay compensation tables, TV anti-flicker/edge/filter/phase tables, Barco panel tables, and SiS mode/ref/VCLK tables.
- Hardware access helpers are external to this slice: `SiS_SetReg*()`, `SiS_GetReg*()`, `SiS_WaitRetrace1()`, `SiS_WaitVBRetrace()`, `SiS_DDC2Delay()`, `SiS_LongDelay()`, `SiS_GenericDelay()`, and ROM macros such as `SISGETROMW`.
- Chip/bridge/panel macros and flags are required for correctness: `SIS_300`, `SIS_315H`, `SIS_330`, `SIS_340`, `SIS_661`, `SIS_740`, `XGI_20`, `VB_SISVB`, `VB_SISLVDS`, `VB_SIS30xBLV`, `VB_SIS301C`, `VB_NoLCD`, `SetCRT2To*`, `TVSet*`, `Panel_*`, `CUT_*`, and mode flag constants.

## Risks And Invariants

- Many ROM accesses trust pointer offsets after `SISGETROMW()` and then index by panel/mode-derived values. Bounds are not checked in this chunk; validity depends on BIOS layout flags and prior ROM validation.
- `SiS_SetCRT2Group()` appears to always return `true`, even after internal helper failures or early disabled-output paths. Callers cannot infer whether I2C/ROM/register programming fully succeeded.
- Chrontel and DDC share mutable I2C state in `SiS_Private`. A caller must not assume DDC pin routing survives a Chrontel register call or vice versa.
- I2C retry loops have bounded retries and can return failure sentinel values, but several callers ignore those failures or fold `0xFFFF` through bitwise operations, especially `SiS_SetCH70xxANDOR()`.
- `SiS_SearchVBModeID()` returns `0` both for not found and for a legitimate table index zero. `SiS_OEM300Setting()` treats zero as failure, so any mode mapped to index zero will skip OEM settings.
- Some functions contain hard-coded comments indicating uncertain hardware behavior, BIOS bugs, or incomplete knowledge. Examples include CH700x macrovision/FSCI handling, CH7019 register meanings, LVDSHL panel assumptions, and empty `SetOEMLCDData()`.
- Delay compensation logic has many overlapping fallbacks. User/detected `PDC` and `PDCA` intentionally override only selected branches; changing branch order can alter panel timing on specific OEM laptops.
- `SetDelayComp661()` uses pixel clock derived from `SiS_GetVCLK2Ptr()` and ROM byte `0x5b` for new ROM paths. Invalid `RTI`, custom clock state, or missing ROM pointer can produce wrong PDC writes.
- `SiS_FinalizeLCD()` restores cached backup Part1 registers only if `Backup_Mode == ModeNo`; otherwise it writes hard-coded centering/expansion defaults that are explicitly described as BIOS-dependent.
- Compile-time conditionals can remove entire support paths. A binary built only for 300 or only for 315 chips will compile different subsets of Chrontel, OEM, and panel logic.

## Unresolved Cross-Chunk References

- The chunk starts mid-function at line 8164. The function signature, `resindex` derivation, initial TV type selection, and local declarations for `SiS_SetCHTVReg()` are immediately before this range.
- Core CRT2 setup helpers called by `SiS_SetCRT2Group()` are defined earlier: `SiS_SearchModeID()`, `SiS_GetRatePtr()`, `SiS_SaveCRT2Info()`, `SiS_GetCRT2Data()`, `SiS_GetLVDSDesData()`, `SiS_SetGroup1()`, `SiS_SetGroup2()`, `SiS_SetGroup2_C_ELV()`, `SiS_SetGroup3()`, `SiS_SetGroup4()`, `SiS_SetGroup4_C_ELV()`, `SiS_SetGroup5()`, `SiS_SetCRT2Sync()`, `SiS_ModCRT1CRTC()`, and `SiS_SetCRT2ECLK()`.
- Static prototypes for CH7019 power helpers and OEM helpers appear earlier in the file; their call sites in bridge enable/disable logic are also before this chunk.
- New-ROM LCD structure helpers such as `GetLCDStructPtr661_2()` are referenced but not defined in this line range.
- Table definitions and struct field semantics for the SiS mode, ref, VCLK, Chrontel, LCD delay, TV filter, and Barco data require earlier file sections and headers.
- The final per-file report must merge this with earlier chunks to capture the complete CRT2 data pipeline and with later chunks if any code follows this 300-series OEM block.
