# Chunk Research: chunk_7a103c981e25_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/atombios.h`
Line range: 5125-9309

## Scope

This chunk is the final and largest tail section of `atombios.h`. It defines ATOMBIOS binary ABI layouts for voltage objects, ASIC profiling/AVFS, SMU/GFX and power-source tables, APU integrated-system-info revisions, spread-spectrum records, BIOS scratch-register bitmaps, command parameter blocks, memory/VRAM tables, VESA/VBE blocks, display-output/DP/AUX/I2C service tables, DIG transmitter analog setting tables, legacy supported-device/TMDS/DVO/XTMDS tables, legacy PowerPlay tables, compatibility aliases, service-signing metadata, and UEFI VFCT ACPI payload structs.

There is no ordinary executable function body here. The effective APIs are C typedefs, unions, bit masks, revision constants, packed-layout directives, flexible arrays, one-element placeholder arrays, and macro helpers used by driver, BIOS parser, and VBIOS command-table callers.

## APIs and ABI Surfaces

- Voltage object v3 family at lines 5126-5231:
  - `VOLTAGE_LUT_ENTRY_V2`, `LEAKAGE_VOLTAGE_LUT_ENTRY_V2`.
  - `ATOM_I2C_VOLTAGE_OBJECT_V3`, `ATOM_GPIO_VOLTAGE_OBJECT_V3`, `ATOM_LEAKAGE_VOLTAGE_OBJECT_V3`, `ATOM_SVID2_VOLTAGE_OBJECT_V3`, `ATOM_MERGED_VOLTAGE_OBJECT_V3`, `ATOM_EVV_VOLTAGE_OBJECT_V3`.
  - `ATOM_VOLTAGE_OBJECT_V3` is a discriminated union whose active member is selected by the common voltage-object header's mode. `ATOM_VOLTAGE_OBJECT_INFO_V3_1` stores three voltage objects.
  - Variable-tail arrays appear in I2C/GPIO/leakage objects; parsers must use header size/mode/count/sentinel semantics rather than `sizeof` the union alone.

- ASIC profiling and AVFS tables at lines 5234-5621:
  - Base `ATOM_ASIC_PROFILING_INFO`, v2.1 ELB/leakage-bin offset table, and v3.1 through v3.6 EVV/AVFS parameter tables.
  - `EFUSE_LOGISTIC_FUNC_PARAM` and `EFUSE_LINEAR_FUNC_PARAM` encode formulas for efuse-to-measured-value conversion.
  - Later revisions add RO fuse parameters, speed-model coefficients, sign bytes, margin controls, DPM derate arrays, load-line slope, AVFS mean/sigma constants, GB droop/fuse tables, and enable flags.

- SMU/GFX/power-source and clock-voltage capability tables at lines 5624-5728:
  - `ATOM_SCLK_FCW_RANGE_ENTRY_V1`, `ATOM_SMU_INFO_V2_1`, `ATOM_GFX_INFO_V2_1`, `ATOM_GFX_INFO_V2_3`.
  - `ATOM_POWER_SOURCE_OBJECT` and `ATOM_POWER_SOURCE_INFO` define PCIe/6-pin/8-pin source metadata with sensor type masks.
  - `ATOM_CLK_VOLT_CAPABILITY` and `_V2` provide SCLK/voltage and display-clock/voltage mapping records.

- Integrated/Fusion system-info revisions at lines 5730-6589:
  - `ATOM_INTEGRATED_SYSTEM_INFO_V6`, `_V1_7`, `_V1_8`, `_V1_9`, `_V1_10`, plus `ATOM_FUSION_SYSTEM_INFO_V1`, `_V2`, `_V3`.
  - These revisions carry APU board parameters such as boot-up engine clocks, firmware/core reference clocks, UMA channel config, LVDS/eDP backlight and spread-spectrum values, capability bitfields, external display connection offset, DP/eDP voltage-swing mode fields, camera data, and display-clock voltage mapping.
  - `ATOM_TDP_CONFIG_BITS` is endian-sensitive, wrapped by `ATOM_TDP_CONFIG`.

- I2C device setup, spread-spectrum, and scratch state at lines 6592-7158:
  - `ATOM_I2C_DATA_RECORD`, `ATOM_I2C_DEVICE_SETUP_INFO`, `ATOM_ASIC_MVDD_INFO`.
  - `ATOM_ASIC_SS_ASSIGNMENT`, `_V2`, `_V3`, and `ATOM_ASIC_INTERNAL_SS_INFO`, `_V2`, `_V3`.
  - BIOS scratch register definitions for S0-S9 define device connection, ROM location, TV standard, active/CRTC state, panel refresh, DOS requests, ACC changes, power/lid/dock/I2C/thermal events, display rotation, I2C busy/completed/aborted states, and packed set/clear operation codes.
  - Driver helper macros `GetIndexIntoMasterTable`, `GET_COMMAND_TABLE_COMMANDSET_REVISION`, and `GET_COMMAND_TABLE_PARAMETER_REVISION` have C and C++ variants.

- VBIOS command parameter blocks at lines 7163-7386:
  - Memory PLL init, GPIO pin control, scaler enable, hardware icon cursor, graph surface enable v1.1-v1.4, memory cleanup, display surface size v1/v2, palette data control, interrupt service v2, efuse read parameters, indirect I/O access, and OEM I2C info.
  - Many `*_PS_ALLOCATION` aliases reserve command-table scratch parameter space by embedding unrelated reservation structs; callers must match command table revision.

- TV/VESA/memory/MC/VRAM structures at lines 7388-8082:
  - TV mode lookup and scaler-filter pointer tables.
  - Standard VESA timing and VESA-to-internal-mode lookup.
  - Memory vendor blocks, endian-sensitive memory setting IDs, init register blocks, MC init parameter tables, memory density/vendor constants, MCU code header, VRAM module revisions v1-v8, VRAM info headers v2-v4/v2.1/v2.2, DRAM data remap, VRAM GPIO detection, and memory training tables.
  - VRAM revisions are size/version driven. Several table fields are offsets to later data blocks, and several one-element arrays are allocation placeholders for variable-length serialized payloads.

- SW I2C, VBE, BIOS INT, display-output, AUX/DP/I2C service, and HW misc at lines 8085-8568:
  - Software I2C control/data parameter blocks and command constants.
  - VESA/VBE 1.2/2.0/3.0 compatible info blocks and flat-panel info.
  - BIOS extended function and subfunction codes for device detection/switching, panel control, display info, video state, DPMS, lid/thermal/critical-state notices.
  - Display-output tables `ATOM_DISP_OUT_INFO`, `_V2`, `_V3`, transmitter/encoder info, display clock IDs, display caps, and device priority.
  - AUX and I2C transaction parameters, DP encoder service v1/v2, DPCD training table address macros, HW misc operation parameter blocks, and hardware block instance selection masks.

- DIG transmitter, PHY analog, harvesting, ROM header, and memory-type scratch at lines 8570-8726:
  - `DIG_TRANSMITTER_INFO_HEADER_V3_1`, `_V3_2`, `_V3_3` are offset tables to DP/eDP voltage swing/pre-emphasis, PHY analog, PHY PLL, and spread-spectrum data.
  - `CLOCK_CONDITION_*`, `PHY_CONDITION_*`, and `PHY_ANALOG_SETTING_*` describe conditional register/value lists.
  - `GFX_HAVESTING_PARAMETERS` defines CU/RB/PRIM harvesting requests.
  - `VBIOS_ROM_HEADER` maps PCI ROM/VBIOS header fields and offsets.
  - MC scratch constants map memory-type encodings to strings.

- Obsolete/legacy display and PowerPlay data at lines 8732-9088:
  - Old `ATOM_DAC_INFO`, `COMPASSIONATE_DATA`, supported device info v1/v2/v2.1, TMDS and xTMDS info, DVO encoder control, DFP DPMS status change.
  - Legacy `ATOM_POWERMODE_INFO` v1-v3 and `ATOM_POWERPLAY_INFO` v1-v3, plus power misc flags and OverDrive thermal controller IDs.

- Compatibility aliases and final binary trailer structures at lines 9095-9308:
  - Numerous aliases map old master/data table and command names to newer names.
  - Additional pseudo-device aliases for DFP1I/DFP1X/DFP2I and TV2 extend scratch/device masks.
  - `#pragma pack()` is reset, then `#pragma pack(1)` is used for service-signing metadata and AMD ACPI/VFCT structures, before a final `#pragma pack()` and `#endif`.
  - `#include "pptable.h"` appears after the `_ATOMBIOS_H` include guard closes, which means including `atombios.h` also pulls in PowerPlay table definitions outside this guard.

## Control Flow and Data Flow

- Table revision is the primary dispatch mechanism. Callers inspect `ATOM_COMMON_TABLE_HEADER.ucTableFormatRevision` and `ucTableContentRevision` via the macros at lines 7145-7158, then cast to the matching revisioned struct. This is critical for ASIC profiling, integrated system info, VRAM info, PowerPlay, and display-output tables.
- Voltage-object interpretation is header-mode driven. `ATOM_VOLTAGE_OBJECT_V3` is a union; fields such as I2C control address/offset, GPIO LUT, leakage LUT, SVID2 pins, or EVV DPM entries are meaningful only for the matching voltage mode.
- Many binary tables encode control flow as offsets:
  - Integrated-system tables include `usExtDispConnInfoOffset`.
  - ASIC profiling v2.1 uses leakage-bin and ELB ID/level array offsets.
  - GFX info v2.3 points to EDC/DIDT low/high leakage tables.
  - VRAM and MC tables point to init blocks, register arrays, ucode arrays, DRAM remap arrays, per-tile adjustment arrays, and PHY init tables.
  - DIG transmitter headers point to PHY/eDP analog setting lists.
  - TV/VBIOS/VFCT headers point to LUTs, ROM structures, GOP VBIOS content, and library content.
- BIOS command tables use parameter structs as call contracts. Fields named `ucAction`, `ucEnable`, `ucCmd`, `ucFlag`, `ucStatus`, or unioned input/output fields determine behavior for GPIO, scaler, palette, interrupt, AUX, DP, I2C, HW misc, and display surface operations.
- Scratch-register macros define a shared state protocol between firmware, VBIOS, and driver. Set/clear command macros combine a scratch-register index, bit shift, and set/clear flag into compact operation values.
- Memory/VRAM parsing is sequential and size-driven. Module records carry size/version/count fields, and some older structures include placeholder arrays sized as one for allocation only.

## State and Invariants

- All structs in this file are binary firmware ABI, not normal in-memory domain models. Layout, alignment, field order, integer width, and endianness are semantically significant.
- `ATOM_COMMON_TABLE_HEADER` is the common state prefix for most data tables; readers depend on it for revision and length.
- `ATOM_BIG_ENDIAN` controls bitfield ordering in at least `ATOM_TDP_CONFIG_BITS`, `ATOM_MEMORY_SETTING_ID_CONFIG`, and `ATOM_CONNECTOR_INFO`.
- Count and size fields constrain variable records:
  - Voltage GPIO/leakage entry counts and I2C LUT sentinel.
  - Power source object count.
  - Spread-spectrum assignment count implicit in table size for v2/v3.
  - VRAM module count and module size/version fields.
  - PowerPlay `ucSizeOfPowerModeEntry` and `ucNumOfPowerModeEntries`.
  - Service-info `ucholesNo` and trailing hole array.
- Several comments identify units: clocks commonly use 10 kHz units; voltages use mV or 0.01 mV/100000 fixed-point depending on table; memory sizes appear as 16 MB units, MB, 8 KB blocks, or 512-byte ROM-size units depending on context.
- Some symbolic aliases intentionally duplicate numeric values, e.g. `ATOM_ASIC_PROFILE_ID_EFUSE_VOLTAGE` and `ATOM_ASIC_PROFILE_ID_EFUSE_PERFORMANCE_VOLTAGE` both equal 1.

## Dependencies

- Depends on earlier definitions in `atombios.h` outside this chunk:
  - Primitive typedefs `UCHAR`, `USHORT`, `ULONG`.
  - `ATOM_COMMON_TABLE_HEADER`, `ATOM_VOLTAGE_OBJECT_HEADER_V3`, `VOLTAGE_LUT_ENTRY`, `ATOM_LEAKID_VOLTAGE`, `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO`, `ATOM_I2C_ID_CONFIG_ACCESS`, `ATOM_DTD_FORMAT`, `ATOM_MASTER_LIST_OF_COMMAND_TABLES`, `ATOM_MASTER_LIST_OF_DATA_TABLES`, command parameter structs used as `*_PS_ALLOCATION` reservations, and device/object constants such as `ATOM_DEVICE_*`.
- Depends on compiler and language context:
  - `offsetof` in C mode.
  - C++ casts in `GetIndexIntoMasterTable` when `__cplusplus` is set.
  - Flexible array members and legacy one-element arrays.
  - `#pragma pack` support and correct restoration of packing state.
- Depends on external firmware/BIOS contracts:
  - ATOMBIOS command table revisioning.
  - VBIOS scratch register meanings.
  - VESA/VBE ABI field layout.
  - ACPI VFCT/GOP image layout.
- Pulls `pptable.h` after this header guard at line 9308, so users of `atombios.h` transitively depend on PowerPlay table definitions and any include guards in `pptable.h`.

## Risks and Porting Notes

- Layout drift is the largest risk. Any translation to another language or parser must preserve packed ABI layout where intended, exact field widths, endian-sensitive bitfield order, flexible-array behavior, and placeholder-array semantics.
- `sizeof` is unsafe for many records. Tables with `[]` or `[1]` tails require size/count/offset parsing from the containing BIOS table.
- Revision mismatch can silently reinterpret fields. Integrated system info, ASIC profiling, VRAM info, PowerPlay, and display output have similar-looking revisioned structs with incompatible tails.
- Offset fields must be bounds-checked against the containing firmware image or table length before dereferencing; many comments describe pointer-like offsets but do not define validation rules locally.
- The scratch masks mix 32-bit aggregate masks with byte-specific `b0`/`b1`/`b2`/`b3` variants. Conflating these can set the wrong firmware state.
- Several comments contain typos or stale notes, including obsolete sections and "remove when driver is ready" comments. Treat comments as ABI hints, not proof that a field is unused.
- The `GPIO_PIN_CONTROL_PARAMETERS.ucAction` comment appears inverted relative to the `GPIO_PIN_WRITE`/`GPIO_PIN_READ` macro names; consumers should verify behavior in command-table interpreter code before relying on the comment.
- The final `#include "pptable.h"` outside the include guard can surprise include-order assumptions. Re-including `atombios.h` may skip this file's guarded body but still process `pptable.h` unless `pptable.h` has its own guard.

## Unresolved Cross-Chunk References

- Earlier voltage object modes such as `VOLTAGE_OBJ_VR_I2C_INIT_SEQ`, `VOLTAGE_OBJ_GPIO_LUT`, `VOLTAGE_OBJ_PHASE_LUT`, `VOLTAGE_OBJ_SVID2`, `VOLTAGE_OBJ_MERGED_POWER`, and `VOLTAGE_OBJ_EVV` are referenced but not defined in this chunk.
- Earlier data table and command table master-list structs are required for `GetIndexIntoMasterTable`.
- Earlier device, encoder, connector, display, CRTC, scaler, cursor, and command-table constants are used by comments and aliases but not all defined here.
- `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO`, `ATOM_I2C_ID_CONFIG_ACCESS`, `ATOM_DTD_FORMAT`, `ENABLE_CRTC_PARAMETERS`, `ENABLE_YUV_PS_ALLOCATION`, `WRITE_ONE_BYTE_HW_I2C_DATA_PARAMETERS`, and related command reservation structs are defined outside this chunk.
- `ATOM_DP_TRAINING_TBL_ADDR` is used as the base for DPCD helper addresses but is not defined in this range.
- `ATOM_INIT_REG_BLOCK`, `ATOM_REG_INIT_SETTING`, and memory/VRAM structs defined here point to register semantics and MC/PHY register constants that live elsewhere.
- `pptable.h` is included after the guard and likely supplies PowerPlay/PPLIB structures that should be researched as a separate source file.
