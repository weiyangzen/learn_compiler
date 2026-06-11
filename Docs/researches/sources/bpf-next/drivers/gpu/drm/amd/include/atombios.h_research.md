# Research: sources/bpf-next/drivers/gpu/drm/amd/include/atombios.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/atombios.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/atombios.h/chunk-1329a4ae5546-00001-of-00002_research.md` |
| 2 | 262144-461344 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/atombios.h/chunk-1329a4ae5546-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-1329a4ae5546-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/atombios.h`

This header is the ATOMBIOS wire-format contract shared between AMD GPU VBIOS and software. The visible chunk defines ROM/table headers, master command/data table indices, packed command parameter structs, display/clock/power table schemas, object graph records, and firmware/panel metadata. `#pragma pack(1)` plus pervasive revisioned structs make it ABI-critical rather than ordinary C declarations.

Important symbols and configuration:
- Global contract/versioning: `ATOM_VERSION_MAJOR/MINOR`, `ATOM_HEADER_VERSION`, `ATOM_COMMON_TABLE_HEADER`, `ATOM_ROM_HEADER`, `ATOM_ROM_HEADER_V2_1`.
- Inclusion precondition: `ATOM_BIG_ENDIAN` must be defined before inclusion; many structs use endian-swizzled bitfields.
- Table dispatch: `ATOM_MASTER_LIST_OF_COMMAND_TABLES` and `ATOM_MASTER_LIST_OF_DATA_TABLES` enumerate BIOS command/data table offsets; `ATOM_MASTER_COMMAND_TABLE` and `ATOM_MASTER_DATA_TABLE` wrap them.
- Display/clock control families:
  - Clock/PLL: `COMPUTE_MEMORY_ENGINE_PLL_PARAMETERS[_V2..V5]`, `PIXEL_CLOCK_PARAMETERS[_V2..V7]`, `SET_DCE_CLOCK_PARAMETERS_V1_1/V2_1`, `ADJUST_DISPLAY_PLL_*`.
  - CRTC/display timing: `SET_CRTC_TIMING_PARAMETERS`, `SET_CRTC_USING_DTD_TIMING_PARAMETERS`, `BLANK_CRTC_PARAMETERS`, `SELECT_CRTC_SOURCE_PARAMETERS[_V2/_V3]`.
  - Encoder/transmitter: `DIG_ENCODER_CONTROL_PARAMETERS[_V2..V5]`, `DIG_TRANSMITTER_CONTROL_PARAMETERS[_V2..V1_6]`, `EXTERNAL_ENCODER_CONTROL_PARAMETERS_V3`, `LVDS_ENCODER_CONTROL_PARAMETERS[_V2/_V3]`, `DVO_ENCODER_CONTROL_PARAMETERS_V3/V1_4`.
- Firmware/data schemas:
  - Firmware/system: `ATOM_FIRMWARE_INFO[_V1_2..V2_2]`, `ATOM_INTEGRATED_SYSTEM_INFO[_V2/_V5]`.
  - Panel/display: `ATOM_LVDS_INFO[_V12]`, `ATOM_LCD_INFO_V13`, `ATOM_SPREAD_SPECTRUM_INFO`, `ATOM_ANALOG_TV_INFO`, `ATOM_COMPONENT_VIDEO_INFO[_V21]`.
  - Object model: `ATOM_OBJECT_HEADER[_V3]`, `ATOM_DISPLAY_OBJECT_PATH[_TABLE]`, `ATOM_OBJECT_TABLE`, numerous `ATOM_*_RECORD` variants.
  - Voltage: `SET_VOLTAGE_PARAMETERS[_V1_3]`, `GET_VOLTAGE_INFO_*`, `ATOM_VOLTAGE_OBJECT[_V2]`, `ATOM_VOLTAGE_OBJECT_HEADER_V3`.
- Compatibility aliases are extensive, e.g. `ReadEDIDFromHWAssistedI2C`, `UNIPHYTransmitterControl`, `LVDS_Info`, `DAC2OutputControl`; these preserve older parser/firmware expectations.

Dependencies and integration role:
- Depends on fixed-size BIOS scalar types (`UCHAR`, `USHORT`, `ULONG`), with `_H2INC` fallback typedefs.
- Comments reference external IDs/config from files not shown here, especially `objectid.h` and `AtomConfig.h`; many fields are only meaningful when interpreted with those enums/macros.
- Used by driver code to locate ATOM ROM tables by offset, choose a table revision, marshal packed parameter blocks, and interpret returned values exactly as firmware expects.

Risks:
- Extremely layout-sensitive: packed structs, flexible array members, unions, and bitfields mean any compiler/layout mismatch breaks parsing or command execution.
- Endianness hazards are everywhere; many bitfields invert field order under `ATOM_BIG_ENDIAN`.
- Units are inconsistent across APIs: 10 kHz, 100 Hz, MHz, mV, PWM-derived values, and bit-packed control bytes coexist.
- Revision drift is a major risk: many `_Vn` variants reuse names/semantics with subtle field repurposing, especially pixel clock, DIG encoder/transmitter, firmware info, LCD info, and voltage info.
- Backward-compatibility macros can obscure the true table/function used by newer code.
- Reserved fields are often documented as “don’t use”; code must not assume semantics not stated in the specific revision.

Study notes:
- Read this as a binary schema, not as implementation logic.
- Start from `ATOM_ROM_HEADER` -> `usMasterCommandTableOffset/usMasterDataTableOffset` -> relevant master list entry -> pointed table header with `ucTableFormatRevision` and `ucTableContentRevision`.
- When studying any command/data path, pair the top-level table entry with the exact parameter struct revision visible here.
- Track three recurring themes: display routing/object graph, clock/PLL programming, and panel/power metadata.
- For this chunk specifically, the object-record system and display-path structs are central for understanding how connectors, encoders, GPIO/I2C, HPD, and AUX/DDC are described without hardcoding board layouts.

### Chunk 2: `chunk-1329a4ae5546-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/atombios.h`

This chunk is a large ABI/header-definition segment for AMD AtomBIOS/VBIOS tables. It defines binary layouts, command parameter blocks, scratch-register bit masks, memory/VRAM descriptors, integrated-system-info table revisions, display output metadata, spread-spectrum tables, VESA/VBE structures, and compatibility aliases used by AMD GPU driver/VBIOS tooling.

Important symbols include `ATOM_VOLTAGE_OBJECT_*` variants for GPIO/I2C/leakage/SVID2/EVV voltage control, `ATOM_ASIC_PROFILING_INFO_V3_*` for EVV/AVFS parameters, `ATOM_INTEGRATED_SYSTEM_INFO_V6` and `_V1_7` through `_V1_10` for APU platform configuration, `ATOM_FUSION_SYSTEM_INFO_*`, `ATOM_ASIC_INTERNAL_SS_INFO_*`, BIOS scratch masks `ATOM_S0_*` through `ATOM_S9_*`, command parameter structs such as `PROCESS_I2C_CHANNEL_TRANSACTION_PARAMETERS`, `PROCESS_AUX_CHANNEL_TRANSACTION_PARAMETERS`, and memory structures `ATOM_VRAM_MODULE_V1` through `_V8`, `ATOM_VRAM_INFO_*`, `ATOM_MEMORY_TIMING_FORMAT*`, and `ATOM_MC_INIT_PARAM_TABLE*`.

Dependencies visible by reference include earlier definitions of core typedefs (`UCHAR`, `USHORT`, `ULONG`), table headers (`ATOM_COMMON_TABLE_HEADER`), display/device constants, I2C access structs, command parameter structs, and object-table types. The file ends by including `"pptable.h"` after the include guard, so consumers of `atombios.h` also receive PowerPlay table definitions.

Integration role is ABI-heavy: most structs mirror packed firmware tables and command-table parameter blocks, so field order, width, and packing are part of the interface. Driver code likely indexes AtomBIOS master tables using `GetIndexIntoMasterTable`, decodes table revisions with `GET_*_REVISION`, parses offsets into variable-sized embedded tables, and uses masks to communicate display, power, I2C, DP AUX, memory, and thermal state with VBIOS/firmware.

Major risks are layout sensitivity and unsafe-looking legacy patterns. Many structs use flexible arrays (`[]`) or one-element placeholder arrays (`[1]`) for variable trailing data; callers must validate table sizes before indexing. Several bitfield layouts are endian-conditional under `ATOM_BIG_ENDIAN`, so any parser must preserve those definitions exactly. `#pragma pack()` and `#pragma pack(1)` are used around BIOS/ACPI data, making accidental include-order or packing changes dangerous. Numerous fields are offsets into the same binary blob, not native pointers. Some aliases and “obsolete” compatibility defines map old names to newer tables, which can hide semantic mismatches.

Study notes: treat this file as schema/ABI documentation rather than normal C logic. Read table revisions before choosing a struct version. Pay attention to units in comments: many clocks are `10kHz`, spread spectrum often uses `0.01%` or `10Hz`, voltages use mixed units such as `mV`, `0.01mV`, or `100000` scaling. For parser/compiler work, useful themes are packed binary layout preservation, versioned schema evolution, offset-based embedded records, and the interaction between generated firmware tables and C consumers.
