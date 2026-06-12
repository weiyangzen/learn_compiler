# Chunk Research: chunk_1ccee0e088a5_0002

Source path: `sources/linux/drivers/gpu/drm/radeon/atombios.h`
Line range: 5117-7980

## Scope

This chunk is the final large segment of Radeon's legacy ATOM BIOS ABI header. It contains packed C structure declarations, unions, bitfield-compatible accessors, command parameter blocks, BIOS scratch-register masks, VESA/VBE data layouts, DisplayPort/I2C transaction layouts, legacy PowerPlay tables, compatibility aliases, and the closing `#pragma pack()` / include guard. It ends by including `pptable.h` after `_ATOMBIOS_H` closes.

There is almost no executable C logic in this range. The behavioral surface is an ABI: C code, ATOM table interpreters, VBIOS scripts, ACPI VFCT parsing, and BIOS binary data must agree exactly on field order, width, packing, endianness conventions, and revision-specific table selection.

## APIs And Exported Surface

- `ATOM_INTEGRATED_SYSTEM_INFO_V1_8` and `ATOM_FUSION_SYSTEM_INFO_V2` describe Kaveri/Kabini APU integrated system data, including boot clocks, Dentist VCO, UMA clock, display-clock voltage capability, requested display vector, VBIOS/GPU/system capability flags, PWM/backlight parameters, thermal limits, ACP reserved memory, spread-spectrum settings, LVDS timing overrides, NB p-state clocks/voltages, TDP config, available SCLK list, and embedded external display connector info.
- External spread-spectrum and I2C setup data is exposed through `ATOM_I2C_DATA_RECORD`, `ATOM_I2C_DEVICE_SETUP_INFO`, `ATOM_ASIC_MVDD_INFO`, `ATOM_MCLK_SS_INFO`, `ATOM_ASIC_SS_ASSIGNMENT`, `_V2`, `_V3`, and `ATOM_ASIC_INTERNAL_SS_INFO*`.
- BIOS scratch register state is exported as `ATOM_S0_*` through `ATOM_S9_*` bit masks, byte-lane variants, shift constants, and compact set/clear opcodes such as `SET_ATOM_S6_DEVICE_CHANGE`, `CLEAR_ATOM_S6_LID_STATE`, and `SET_ATOM_S7_DOS_8BIT_DAC_EN`.
- Driver helper macros `GetIndexIntoMasterTable`, `GET_COMMAND_TABLE_COMMANDSET_REVISION`, `GET_COMMAND_TABLE_PARAMETER_REVISION`, `GET_DATA_TABLE_MAJOR_REVISION`, and `GET_DATA_TABLE_MINOR_REVISION` provide compile-time or pointer-based access to ATOM master table indexes and table revision fields.
- VBIOS command parameter structs include memory PLL init, GPIO pin control, scaler enable, hardware icon/cursor enable, graphics surface enable variants, memory cleanup, display surface size query, palette data control, interrupt service, indirect I/O access, SW I2C, AUX/I2C transactions, DP encoder service, hardware misc operation, hardware block instance select, DVO encoder control, and DFP DPMS status change.
- Legacy video tables include OEM info, internal TV standard mode pointers, TV mode/scaler lookup structs, standard VESA timing tables, VESA-to-extended-mode mapping, VBE information blocks, flat panel info, and VESA mode info.
- Memory/VRAM ABI definitions include memory vendor blocks, memory setting IDs, MC init register blocks, memory density/vendor IDs, MCuCode header metadata, VRAM module versions V1-V7, memory timing formats V0/V1/V2, VRAM info headers V2/V3/V4/V2_1, VRAM GPIO detection, and memory training info.
- Display output ABI definitions include BIOS function/subfunction constants, transmitter/encoder info tables, display clock source descriptors, `ATOM_DISP_OUT_INFO*`, DP AUX/service tables, DIG transmitter PHY/PLL analog settings, GFX harvesting parameters, memory scratch memory-type masks/strings, DAC/TMDS/xTMDS/connector/supported-device tables, and DVO/encoder attributes.
- Legacy PowerPlay ABI is provided by `ATOM_POWERMODE_INFO` V1/V2/V3, `ATOM_POWERPLAY_INFO` V1/V2/V3, `ATOM_PM_MISCINFO*` policy flags, overdrive interrupt bits, thermal controller IDs, and the fixed `ATOM_MAX_NUMBEROF_POWER_BLOCK` count.
- The ACPI VFCT/GOP BIOS surface is exported as `AMD_ACPI_DESCRIPTION_HEADER`, `UEFI_ACPI_VFCT`, `VFCT_IMAGE_HEADER`, `GOP_VBIOS_CONTENT`, and `GOP_LIB1_CONTENT`.
- The chunk also publishes many compatibility aliases mapping older names to newer table or command names, for example `Object_Info` to `Object_Header`, `DispOutInfo` to `TV_VideoMode`, `DFP1OutputControl` to `TMDSAOutputControl`, and `ATOM_SUPPORTED_DEVICES_INFO_LAST` to `ATOM_SUPPORTED_DEVICES_INFO_2d1`.

## Control Flow

There is no runtime control flow implemented in this chunk. The closest equivalents are data-driven dispatch contracts:

- `GetIndexIntoMasterTable(COMMAND|DATA, FieldName)` computes a master-table index from a struct field offset. Callers use that index with ATOM parser helpers such as `atom_parse_data_header()` or `atom_execute_table*()` outside this file.
- Revisioned structures encode parse-time branching. In-tree consumers use unions around these declarations and select members by table format/content revisions, for example integrated system info V1.8, VRAM info header V2.1, and PowerPlay info V3.
- Command parameter structures define inputs and outputs for firmware command tables. The command's actual control flow lives in ATOM BIOS bytecode or parser code, not here.
- Scratch-register set/clear macros encode a scratch register number, bit shift, and set/clear flag into compact values consumed by external BIOS/driver machinery.
- Flexible-array and offset-based tables require consumers to walk variable-length binary blobs using counts, sizes, and offsets such as `ucNumOfVRAMModule`, `usModuleSize`, `usMemAdjustTblOffset`, `usDPVsPreEmphSettingOffset`, `ptrTransmitterInfo`, `lpAuxRequest`, and `VBIOSImageOffset`.

## State And Data Effects

- The chunk defines no storage and performs no I/O by itself. Its state impact comes from consumers interpreting or writing packed BIOS data structures.
- Scratch-register macros describe shared state between BIOS, driver, ACPI callbacks, and possibly DAL-era components: connected devices, ROM location, TV standard, current backlight level, DPMS state, active devices/CRTCs, LCD panel/refresh info, DOS requests, ACC changes, lid/dock/thermal/system-power changes, I2C busy/completed/aborted bits, and ASIC init state.
- Display and link state is represented by connector/device support tables, transmitter/encoder mappings, PPLL/link-clock options, DP AUX/I2C transaction buffers, HPD IDs, sink type fields, training table offsets, and DFP DPMS status parameters.
- Power and thermal policy state is represented by integrated system info, NB p-state clock/voltage arrays, spread-spectrum settings, legacy PowerPlay modes, voltage-drop indexes, LCD refresh-rate selections, PCIe lane counts, temperature ranges, UVD/video/stutter/multidisplay flags, and overdrive thermal controller metadata.
- Memory state is represented by VRAM module descriptions, MC init register patch blocks, timing tables, memory vendor and density constants, memory type scratch bits, MCuCode metadata, GPIO memory-detection pins, and training register lists.
- ACPI VFCT structs describe system firmware state used to locate GOP VBIOS and LIB1 image blocks by offsets and image lengths inside an ACPI table.

## Dependencies

- This header depends on earlier `atombios.h` definitions outside the chunk: base integer typedefs (`UCHAR`, `USHORT`, `ULONG`), `ATOM_COMMON_TABLE_HEADER`, `ATOM_CLK_VOLT_CAPABILITY`, `ATOM_TDP_CONFIG`, `ATOM_AVAILABLE_SCLK_LIST`, `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO`, command parameter blocks used as reserved stack allocations, table list structs, device IDs, and many command/table aliases.
- Correct layout depends on the active `#pragma pack(1)` state inherited from earlier in the file. Line 7911 resets packing, then line 7916 reapplies byte packing for the ACPI structures, and line 7974 resets it again.
- Endianness-sensitive bitfield declarations depend on `ATOM_BIG_ENDIAN`, especially `ATOM_MEMORY_SETTING_ID_CONFIG` and `ATOM_CONNECTOR_INFO`. Many consumers still need explicit little-endian conversion when reading BIOS images.
- Variable-length table parsing depends on C compiler support for zero-length or flexible array members used throughout this header (`ucI2CData[]`, `asI2CData[]`, `asSpreadSpectrum[]`, `aulMemData[]`, `VbiosContent[]`).
- In-tree Radeon and AMDGPU consumers visible outside this chunk use `ATOM_INTEGRATED_SYSTEM_INFO_V1_8`, `ATOM_POWERPLAY_INFO_V3`, `ATOM_VRAM_INFO_HEADER_V2_1`, `PROCESS_AUX_CHANNEL_TRANSACTION_PARAMETERS_V2`, `ATOM_SUPPORTED_DEVICES_INFO_2d1`, and `UEFI_ACPI_VFCT`.
- `pptable.h` is included after the guard closes, so any translation unit including `atombios.h` also receives PowerPlay table definitions from that sibling header. That include ordering is part of the exported surface.

## Risks And Failure Modes

- ABI layout drift is the largest risk. Reordering fields, changing widths, changing packing, replacing zero-length arrays incorrectly, or altering aliases can break binary parsing of VBIOS/ACPI data without obvious compile failures.
- The chunk uses many fixed-size placeholder arrays for allocation while comments say the real count is dynamic. Consumers must honor count/size/offset fields rather than blindly iterating the declared array length.
- Several declarations expose variable trailing data after headers. Unsafe consumers can overrun BIOS blobs if they trust offsets, counts, image lengths, or module sizes without validating them against table bounds.
- Scratch-register bit definitions are shared contracts. Duplicate byte-lane and word/lword aliases make it easy to set the wrong bit while still compiling cleanly.
- Some comments are stale or internally inconsistent: Kaveri/Kabini comments mention Trinity display vectors, typos appear in field names/comments, and legacy sections are marked obsolete but still exported.
- `GPIO_PIN_CONTROL_PARAMETERS.ucAction` comments appear reversed relative to `GPIO_PIN_WRITE`/`GPIO_PIN_READ` names, which can mislead implementers even if existing firmware expects the numeric values.
- `INDIRECT_IO_NBMISC` and `INDIRECT_IO_SMU` both use value `5`, so consumers must know whether that aliasing is intentional for the target ASIC generation.
- ACPI VFCT parsing is offset/length sensitive. Malformed firmware can make `VBIOSImageOffset` or `ImageLength` point outside the ACPI table unless every consumer validates bounds.
- Legacy compatibility aliases hide semantic changes. Code using an old name may actually access a newer or unrelated master-table slot, so refactors around these macros need call-site-level validation.

## Unresolved Cross-Chunk References

- The line range begins in the middle of the preceding integrated system info description; the start of that comment and earlier integrated system info versions are outside this chunk.
- Definitions of many referenced base structs, device constants, command table names, object IDs, and PS allocation structs are earlier in `atombios.h`.
- Actual parser behavior for ATOM commands and data tables lives in `atom.c`, Radeon/AMDGPU ATOM BIOS helpers, and VBIOS bytecode, not in this declaration chunk.
- Hardware register semantics for memory timings, MC init blocks, DIG PHY settings, spread spectrum, and scratch registers require ASIC manuals or adjacent generated headers.
- The `pptable.h` content included after line 7979 is outside this chunk but becomes part of the effective include surface of `atombios.h`.
- The file-level include guard opens before this chunk, so guard naming, initial packing setup, and license/provenance context are unresolved here.
