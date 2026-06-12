# Chunk Research: chunk_4c769f25ea0c_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/atombios.h`
Line range: 1-5124

## Scope

This chunk is the first 5124 lines of the AMD ATOM BIOS shared header. It defines packed VBIOS/driver ABI constants and records used to locate ATOM ROM tables, command tables, data tables, display topology records, firmware VRAM reservations, GPIO/I2C routing, and the beginning of voltage object metadata.

The chunk is declarative. It has no executable C functions, but it is a large public interface: consumers cast bytes from firmware tables into these structures and pass these parameter blocks to ATOM command-table interpreters. `#pragma pack(1)` at line 191 makes the layout byte-aligned, so field order and size are part of the firmware ABI.

Major regions covered here:

- Lines 1-200: license, include guard, required `ATOM_BIG_ENDIAN` selection, basic device/CRTC/PLL/action constants, panel flags, ROM offsets, and string identifiers.
- Lines 208-413: common table headers, ATOM ROM headers, master command-table index, command-table aliases, and per-command table attribute/header types.
- Lines 417-2578: command-table parameter ABIs for clock computation, clock setting, ASIC init, power gating, DAC/DIG/transmitter/output controls, CRTC programming, I2C, power connector detection, spread spectrum, memory training, legacy LVDS/TMDS/DVO encoders, voltage commands, SMU clock info, and TV encoder control.
- Lines 2586-4386: master data-table index and data-table bodies for multimedia, firmware info, integrated system info, virtualization info, encoder/device IDs, GPIO/I2C, timing modes, LCD/LVDS/eDP panels, spread spectrum, analog TV, DPCD, firmware VRAM reservation, and GPIO pin lookup.
- Lines 4395-5124: component-video data, display object/path tables, external display path records, object record types, connector/encoder/router/bracket records, legacy voltage info/formula/control objects, and the start of V3 voltage object mode constants.

## APIs And Data Layouts

The top-level ABI starts with `ATOM_COMMON_TABLE_HEADER` at line 208. Nearly every table in this chunk embeds that header and carries `usStructureSize`, `ucTableFormatRevision`, and `ucTableContentRevision`. `ATOM_ROM_HEADER` and `ATOM_ROM_HEADER_V2_1` define the ROM signature, BIOS runtime/protected-mode offsets, PCI/subsystem fields, and offsets to the master command and data tables; V2.1 adds `ulPSPDirTableOffset`.

`ATOM_MASTER_LIST_OF_COMMAND_TABLES` maps fixed ordinal slots to command-table offsets. The list is very broad: ASIC init, clock programming, display PLL adjustment, CRTC setup, DAC/DIG/transmitter control, I2C/AUX transactions, spread spectrum, voltage, and firmware services. Lines 357-378 add backward-compatible macro aliases, so old names such as `ReadEDIDFromHWAssistedI2C`, `UNIPHYTransmitterControl`, `LVDSEncoderControl`, and `EnableHW_IconCursor` resolve to newer table slots. `ATOM_MASTER_COMMAND_TABLE` wraps this list with a common header.

Clock and PLL parameter APIs include:

- `COMPUTE_MEMORY_ENGINE_PLL_PARAMETERS` through `_V5`, `COMPUTE_GPU_CLOCK_INPUT/OUTPUT_PARAMETERS_V1_6` and `_V1_7`, plus memory clock parameter versions `_V2_1` through `_V2_3`.
- `SET_ENGINE_CLOCK_PARAMETERS`, `SET_MEMORY_CLOCK_PARAMETERS`, `ASIC_INIT_PARAMETERS`, and their parameter-space allocation variants.
- Bit flags such as `SET_CLOCK_FREQ_MASK`, `USE_MEMORY_SELF_REFRESH_MASK`, `SKIP_SW_PROGRAM_PLL`, SR-IOV boot/uCode flags, PLL control flags, and strobe/performance mode flags.

Display encoder and transmitter APIs are versioned heavily. `DAC_ENCODER_CONTROL_PARAMETERS` handles analog DAC standard/action/pixel clock. `DIG_ENCODER_CONTROL_PARAMETERS` through `_V5` handle DP/LVDS/DVI/HDMI/SDVO modes, link rates, DIG selections, panel mode setup, DP link training commands, stream setup, and link setup. `DIG_TRANSMITTER_CONTROL_PARAMETERS` through `_V1_6` describe PHY/transmitter control, link selection, coherent mode, reference clock source, HPD selection, DP voltage swing/pre-emphasis lane sets, connector object IDs, and front-end encoder selection.

CRTC and pixel-clock APIs include `BLANK_CRTC_PARAMETERS`, `ENABLE_CRTC_PARAMETERS`, `SET_CRTC_OVERSCAN_PARAMETERS`, `SELECT_CRTC_SOURCE_PARAMETERS` through `_V3`, `PIXEL_CLOCK_PARAMETERS` through `_V7`, `SET_DCE_CLOCK_PARAMETERS_V1_1` and `_V2_1`, and `SET_CRTC_TIMING_PARAMETERS`. These encode CRTC IDs, encoder IDs/modes, pixel or DCE clock sources, HDMI deep-color ratios, DP reference-clock generation/bypass, overscan, blanking colors, and timing values.

I2C/AUX-related command parameter APIs include legacy EDID read/write structures (`READ_EDID_FROM_HW_I2C_DATA_PARAMETERS`, `WRITE_ONE_BYTE_HW_I2C_DATA_PARAMETERS`, `SET_UP_HW_I2C_DATA_PARAMETERS`) and data-table I2C routing records later in the chunk (`ATOM_I2C_ID_CONFIG`, `ATOM_GPIO_I2C_ASSIGMENT`, `ATOM_GPIO_I2C_INFO`). `ATOM_I2C_ID_CONFIG` is a bitfield/union wrapper whose interpretation changes for big vs little endian.

`ATOM_MASTER_LIST_OF_DATA_TABLES` and `ATOM_MASTER_DATA_TABLE` mirror the command table pattern for static firmware data. The list includes firmware info, LCD/panel info, GPIO/I2C, VRAM usage, GPIO pin LUT, graphics/power/system info, object header, VRAM info, memory training, voltage objects, and service info. Compatibility aliases map older table names such as `LVDS_Info`, `DAC_Info`, `TMDS_Info`, and `ComponentVideoInfo` to newer slots.

Display topology APIs start around line 4486. `ATOM_OBJECT_HEADER` and `_V3` point to connector/router/encoder/protection/display-path/misc object tables. `ATOM_DISPLAY_OBJECT_PATH`, `ATOM_DISPLAY_EXTERNAL_OBJECT_PATH`, `ATOM_OBJECT_TABLE`, and `ATOM_SRC_DST_TABLE_FOR_ONE_OBJECT` describe object graph routing. `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO` adds fixed external path entries with GUID, AUX/DDC LUT index, HPD LUT index, channel mapping, P/N inversion, external encoder object, and path capabilities.

Object record APIs use `ATOM_COMMON_RECORD_HEADER` followed by typed payloads. Visible record types cover I2C, HPD interrupts, output protection, connector device tags, obsolete DVI/JTAG/FPGA control records, generic GPIO control, DVO connector flow control, connector hardcoded DTDs, router DDC/data-clock muxing, external HPD/AUXDDC LUTs, object links, remote capability, encoder capabilities, bracket layout, and forced TMDS capability.

Voltage APIs are split between command parameters and data objects. Command parameters include `SET_VOLTAGE_PARAMETERS`, `_V2`, `_V1_3`, and `GET_VOLTAGE_INFO_INPUT/OUTPUT_PARAMETER_V1_1` through `_V1_3`, with modes for set voltage, regulator init, phase, leakage ID, SVID2, and EVV voltage. Data objects include legacy `ATOM_VOLTAGE_INFO`, `ATOM_VOLTAGE_FORMULA`, `ATOM_VOLTAGE_FORMULA_V2`, `ATOM_VOLTAGE_CONTROL`, `ATOM_VOLTAGE_OBJECT`, `_V2`, and object-info wrappers. The chunk ends just after `ATOM_VOLTAGE_OBJECT_HEADER_V3` and the first V3 voltage object mode constants.

## Control Flow

There is no runtime control flow in this chunk. The meaningful control flow is compile-time and firmware-interpreter driven:

- The include guard `_ATOMBIOS_H` wraps almost the whole file.
- The header requires `ATOM_BIG_ENDIAN` to be defined before inclusion. If it is absent, preprocessing fails at lines 39-41.
- `_H2INC` switches a small compatibility path for `ULONG`, `UCHAR`, and `USHORT` typedefs and disables several C bitfield struct definitions in favor of raw union access.
- `ATOM_BIG_ENDIAN` controls the order of many bitfields, including table attributes, clock encodings, encoder/transmitter configs, I2C IDs, mode misc info, DP/DVI channel mapping, and encoder capability records.
- Runtime dispatch happens outside this header: driver or firmware code reads a master-table offset, selects a command/data table by fixed slot, checks the table revision, and then interprets the corresponding parameter or data structure version from this header.

Versioned structures imply control decisions in consumers. For example, callers must choose the correct `DIG_ENCODER_CONTROL_PARAMETERS_*` layout by command table content revision, pick the right `PIXEL_CLOCK_PARAMETERS_*` layout by SetPixelClock revision, and treat LCD/LVDS table revisions differently (`ATOM_LVDS_INFO`, `_V12`, `ATOM_LCD_INFO_V13`).

## State And Data Model

The persistent state represented by this chunk is firmware-provided binary data and parameter-space scratch data, not ordinary kernel-owned state.

Most numeric clock fields use 10 kHz units, with exceptions called out inline: `PIXEL_CLOCK_PARAMETERS_V7.ulPixelClock` is in 100 Hz units, some DCE clock flows return actual frequencies, voltage can be mV or 0.01 mV depending on EVV output version, and power/current fields use their own units. Many fields are dual-use input/output members; PLL calculators return divisors in the same parameter block used for requested clock input.

Several data structures use flexible or variable-length arrays:

- `ATOM_GPIO_PIN_LUT.asGPIO_Pin[]`
- `ATOM_DISPLAY_OBJECT_PATH.usGraphicObjIds[]`
- `ATOM_DISPLAY_OBJECT_PATH_TABLE.asDispPath[]`
- `ATOM_OBJECT_TABLE.asObjects[]`
- `ATOM_CONNECTOR_DEVICE_TAG_RECORD.asDeviceTag[]`
- `ATOM_OBJECT_GPIO_CNTL_RECORD.asGpio[]`
- `ATOM_BRACKET_LAYOUT_RECORD.asConnInfo[]`

Parsing these safely depends on containing table sizes, record sizes, and object offsets rather than C `sizeof()` alone.

Device state is encoded mostly as bit vectors and ID namespaces. `ATOM_DEVICE_*_INDEX` and `ATOM_DEVICE_*_SUPPORT` map CRT/LCD/TV/DFP/CV devices to support bits. Encoder IDs distinguish internal DAC/TV/DVO/DIG instances and external encoders. Connector type macros distinguish VGA, DVI variants, HDMI, LVDS, DisplayPort, and case-specific connectors. Panel state is encoded in `ATOM_PANEL_MISC_*`, V13 LCD misc flags, LCD special handling capability flags, and DPCD capability bytes.

Firmware-reserved VRAM state is modeled with fixed offsets for HW cursor/icon surfaces, EDID storage, DTD/STD timing tables for multiple devices, DP training data, and stack storage. `ATOM_VRAM_RESERVE_SIZE` derives a reserved size in KB, while `ATOM_VRAM_USAGE_BY_FIRMWARE` and `_V1_5` describe the actual reservation filled at runtime by BIOS logic.

GPIO state is described at several levels: I2C GPIO assignments, generic GPIO pin LUT entries, component-video GPIO mode data, object GPIO control records, HPD records, and router mux records. The same `GPIO_ID` namespace is reused for voltage control, AC/DC switch, VRHOT, PCC, efuse cut, DRAM self-refresh, and thermal interrupt pins.

## Dependencies

This header depends on Linux/driver typedefs for `UCHAR`, `USHORT`, and `ULONG` unless `_H2INC` supplies them. It also depends on callers defining `ATOM_BIG_ENDIAN` consistently with the target ABI. The packed layout depends on compiler support for `#pragma pack(1)` and the C bitfield ordering selected by the preprocessor branches.

Several identifiers in comments and field meanings are defined outside this chunk or outside this file:

- Object and connector IDs are referenced as being defined in `objectid.h`.
- PowerPlay, voltage dependency, and PP table concepts are referenced but not defined here.
- Hardware register details for GPIO/I2C masks, PLLs, DCE clocks, SMU/DFS, DPCD bytes, and VRM IDs are interpreted by AMDGPU display/power code and hardware specs.
- The final file includes `pptable.h` after the include guard, but that include is beyond this chunk and is not part of this line range.

The visible ABI also depends on command/data tables in actual VBIOS images being revision-compatible with these definitions. A consumer must combine the table offset from the master table, the common table revision fields, and the appropriate versioned structure from this header.

## Risks

The largest risk is ABI drift. These structures are byte-packed firmware contracts; adding padding, changing field types, moving fields, or relying on natural alignment would break parsing and command execution against existing VBIOS images.

Bitfields are high risk across endian and compiler boundaries. The header tries to compensate with `ATOM_BIG_ENDIAN` branches, but code that bypasses the provided raw union accessors or assumes little-endian bit ordering can misread flags such as table attribute sizes, clock flags, encoder selectors, I2C IDs, channel mappings, and capability bits.

Many structures are versioned but similarly named. Passing a V5 DIG encoder command to a table expecting V3, or parsing `PIXEL_CLOCK_PARAMETERS_V7` as V5/V6, would reinterpret unrelated fields as action, mode, clock, or reserved data. Several macros deliberately alias old names to new table slots, which preserves compatibility but can hide semantic changes.

Several comments identify obsolete, renamed, or incorrect definitions. Examples include `MPLL_CNTL_FLAG_BYPASS_AD_PLL` being a wrong-name alias, DFP/TV/LVDS legacy aliases, old external encoder control records replaced by GPIO control records, and `ATOM_ENCODER_CAP_RECORD_HBR2` being repurposed as MST enable after SI. Automated migration or documentation should preserve these historical aliases.

Offset and length parsing risks are substantial. Object tables and record lists use offsets and flexible arrays inside a firmware blob. A corrupt or unexpected VBIOS can point outside the containing table, overlap records, or advertise inconsistent sizes. Safe consumers need bounds checks against `usStructureSize`/record size and the ROM image length.

The chunk boundary cuts the voltage object V3 section immediately after the mode constants begin. Any report or generator using only this chunk would know the V3 header and mode IDs but not the concrete V3 object body layouts that those mode IDs reference.

## Unresolved Cross-Chunk References

- Lines after 5124 continue the V3 voltage object definitions referenced by `VOLTAGE_OBJ_GPIO_LUT`, `VOLTAGE_OBJ_VR_I2C_INIT_SEQ`, `VOLTAGE_OBJ_PHASE_LUT`, `VOLTAGE_OBJ_SVID2`, `VOLTAGE_OBJ_EVV`, and leakage LUT constants.
- Later chunks likely define the rest of `VoltageObjectInfo`, power-source/service tables, additional data-table definitions, legacy PowerPlay tables, compatibility aliases, the closing include guard, and the trailing `pptable.h` include.
- Object IDs, connector IDs, and ASIC encoder IDs referenced in comments require `objectid.h` or surrounding AMDGPU headers for complete enum meaning.
- Command-table execution semantics are outside this header. The parameter layouts here must be paired with the ATOMBIOS parser/interpreter and AMDGPU callers to understand side effects such as PLL programming, link training, voltage regulator I2C sequences, GPIO writes, and VRAM reservation setup.
- Firmware table validation rules are not specified here beyond size/revision fields and comments. Cross-chunk or consumer research is needed to determine how Linux validates ATOM ROM offsets, table sizes, object record chains, and malformed VBIOS data.
