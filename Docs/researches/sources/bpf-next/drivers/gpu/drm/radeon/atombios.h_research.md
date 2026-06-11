# Research: sources/bpf-next/drivers/gpu/drm/radeon/atombios.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/radeon/atombios.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/radeon/atombios.h/chunk-e07aacd890a7-00001-of-00002_research.md` |
| 2 | 262144-399303 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/radeon/atombios.h/chunk-e07aacd890a7-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e07aacd890a7-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios.h`

Partial view of a large Radeon ATOM BIOS ABI header. It defines byte-packed ROM table layouts, command-table parameter blocks, data-table schemas, device/encoder identifiers, and bit masks shared between VBIOS firmware and the DRM Radeon driver.

Important configuration:
- Requires `ATOM_BIG_ENDIAN` to be defined before inclusion; otherwise compilation fails.
- Uses `#pragma pack(1)`, so all structs are ABI/binary-layout sensitive.
- Version base: `ATOM_VERSION_MAJOR`, `ATOM_VERSION_MINOR`, `ATOM_HEADER_VERSION`.
- ROM discovery offsets include `OFFSET_TO_POINTER_TO_ATOM_ROM_HEADER`, `OFFSET_TO_ATOM_ROM_IMAGE_SIZE`, and ATOMBIOS string/bus-memory offsets.
- `_H2INC` and `UEFI_BUILD` alter typedef behavior for header conversion/firmware builds.

Important symbols:
- `ATOM_COMMON_TABLE_HEADER` is the shared prefix for ROM data tables.
- `ATOM_ROM_HEADER` anchors firmware signature `"ATOM"` and master command/data table offsets.
- `ATOM_MASTER_COMMAND_TABLE` / `ATOM_MASTER_LIST_OF_COMMAND_TABLES` enumerate BIOS command-table entry offsets such as `ASIC_Init`, `SetEngineClock`, `SetMemoryClock`, `SetPixelClock`, encoder/transmitter control, voltage, I2C, AUX, DP service, etc.
- `ATOM_MASTER_DATA_TABLE` / `ATOM_MASTER_LIST_OF_DATA_TABLES` enumerate data-table offsets such as `FirmwareInfo`, `LCD_Info`, `GPIO_I2C_Info`, `PowerPlayInfo`, `Object_Header`, `VRAM_Info`, `VoltageObjectInfo`, and `IntegratedSystemInfo`.
- Command parameter structs are revisioned heavily: PLL clock computation, CRTC control, pixel clock setup, DIG encoder/transmitter control, external encoder control, spread spectrum, voltage, I2C, TV/DAC/LVDS/DVO control.
- Data schemas include firmware info versions, integrated system info versions, LCD/LVDS info, GPIO/I2C tables, object tables, connector records, VRAM reservation tables, voltage objects, ASIC profiling, and power source info.

Dependencies visible in the chunk:
- Relies on firmware-sized integer aliases `UCHAR`, `USHORT`, `ULONG`; they are conditionally typedef’d only under `_H2INC`, so normal kernel builds must provide them elsewhere.
- Comments reference `objectid.h` for connector/encoder object IDs, but that file is not included in this chunk.
- Several table fields are offsets into the same BIOS image or into nested table bodies, so consumers must combine these definitions with parser bounds checks elsewhere.

Integration role:
- This header is the binary contract between Radeon driver code and ATOMBIOS ROM blobs. Driver code can locate master tables, dispatch firmware command tables, and parse firmware data tables by casting packed BIOS bytes into these structs.
- It supports many ASIC generations by preserving older layouts and adding versioned alternatives rather than replacing structs.
- Backward-compatible `#define` aliases map old command/data table names to newer fields, which lets older call sites compile against newer master table layouts.

Risks and sharp edges:
- ABI layout is fragile: changing field order, type size, packing, or bitfield order would break firmware parsing.
- Bitfields are guarded by `ATOM_BIG_ENDIAN`; incorrect endianness configuration changes interpretation of packed BIOS bits.
- Many structures contain variable-length trailing arrays (`[]`) or fixed placeholder arrays used as variable payloads; readers must use table sizes, counts, and offsets rather than `sizeof` assumptions.
- Several comments mention obsolete names, wrong historical names, or compatibility aliases; cleanup could silently break older BIOS/table revisions.
- Units vary by field: many clocks are 10 kHz, some MHz, some Hz, some 10 Hz, timing delays in 4 ms/10 ms/0.01 us, voltages in mV or VID/phase IDs.
- The chunk includes typo-preserving identifiers like `DYNAMICE_*`, `ASSIGMENT`, `Votlage`, and `tanslator`; these likely must remain stable ABI names.
- `#pragma pack(1)` is opened here; the matching restore/pop is not visible in this chunk.
- The prompt ends mid-comment in `ATOM_INTEGRATED_SYSTEM_INFO_V1_7`, so later definitions and header closure are unavailable.

Study notes:
- Start with the master flow: ROM header -> master command/data table -> per-table offset -> revisioned table header -> version-specific payload.
- Treat every `*_Vx` struct as a historical ABI version, not as a normal refactor target.
- For display bring-up, focus on `DIG_ENCODER_CONTROL_PARAMETERS*`, `DIG_TRANSMITTER_CONTROL_PARAMETERS*`, `PIXEL_CLOCK_PARAMETERS*`, `ADJUST_DISPLAY_PLL_*`, and CRTC timing structs.
- For power/clocking, focus on firmware info, PLL compute structs, voltage objects, spread-spectrum structs, and integrated system info.
- For connector topology, focus on `ATOM_OBJECT_HEADER`, object/path tables, object records, HPD/I2C records, and external display connection info.

### Chunk 2: `chunk-e07aacd890a7-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios.h`

This chunk is almost entirely ABI/header definition for Radeon ATOM BIOS/VBIOS data tables. It defines packed binary layouts, bit masks, table aliases, and command parameter blocks used by the driver and/or VBIOS parser. There is little executable behavior here; correctness depends on exact field order, sizes, packing, and legacy names.

Important symbols include `ATOM_INTEGRATED_SYSTEM_INFO_V1_8` and `ATOM_FUSION_SYSTEM_INFO_V2` for Kaveri/Kabini APU system information, display clock voltage requirements, UMA/memory settings, LVDS/backlight timing, spread-spectrum configuration, and embedded `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO`. Spread-spectrum and external clock-chip support is represented by `ATOM_I2C_DATA_RECORD`, `ATOM_I2C_DEVICE_SETUP_INFO`, `ATOM_ASIC_SS_ASSIGNMENT[_V2/_V3]`, and `ATOM_ASIC_INTERNAL_SS_INFO[_V2/_V3]`.

The BIOS scratch-pad section defines many `ATOM_S0` through `ATOM_S9` bit masks for connected devices, active CRTCs, DPMS state, LCD refresh, I2C state, lid/dock changes, thermal/critical events, and display reconfiguration. The paired byte-level masks are important because BIOS code may address the same scratch registers at byte granularity. Setter/clearer macros such as `SET_ATOM_S6_DEVICE_CHANGE` encode scratch-table index, bit shift, and set/clear flag into compact command values.

The driver-facing macros include `GetIndexIntoMasterTable`, `GET_COMMAND_TABLE_COMMANDSET_REVISION`, and `GET_COMMAND_TABLE_PARAMETER_REVISION`, with separate C and C++ implementations. These depend on `offsetof` or C++ pointer arithmetic over `ATOM_MASTER_LIST_OF_*_TABLES`, so they are compile-time layout helpers rather than runtime table parsing.

The VBIOS-only region defines command parameter structs for PLL init, GPIO pin control, scaler control, hardware cursor/icon, graph surface setup, palette access, interrupts, indirect IO access, AUX/I2C transactions, DP encoder service, display output metadata, hardware block selection, DIG transmitter analog/PLL settings, and GFX harvesting. Many structures are command-table parameter blocks and allocation overlays, so field size and union use matter.

The memory/VRAM definitions are a major ABI surface: `ATOM_MEMORY_SETTING_ID_CONFIG`, `ATOM_INIT_REG_BLOCK`, `ATOM_MC_INIT_PARAM_TABLE`, `ATOM_VRAM_MODULE_V1` through `V7`, `ATOM_MEMORY_TIMING_FORMAT` variants, and `ATOM_VRAM_INFO_*`. These describe memory vendor/device geometry, timing registers, channel maps, module sizes, refresh factors, GDDR/DDR mode registers, memory training, and init register tables. Variable-length members and offset fields indicate the BIOS blob stores compact, versioned table chains rather than ordinary fixed C objects.

Dependencies visible in this chunk include previously defined AMD-style integer aliases (`UCHAR`, `USHORT`, `ULONG`), common ATOM table types such as `ATOM_COMMON_TABLE_HEADER`, `ATOM_I2C_ID_CONFIG_ACCESS`, `ATOM_DTD_FORMAT`, `ENABLE_CRTC_PARAMETERS`, and many device constants defined earlier in the same header. The file ends by restoring packing, defining packed AMD ACPI/VFCT/GOP image structures, closing `_ATOMBIOS_H`, then including `"pptable.h"`.

Integration role: this file is the shared schema between the Radeon DRM driver and ATOM BIOS binaries. Driver code can use these layouts to locate master/data tables, interpret firmware-provided display and memory configuration, execute command tables with correctly shaped parameter blocks, and read/write BIOS scratch registers. The ACPI VFCT structs support locating GOP/VBIOS image content exposed through firmware tables.

Risks and study notes: packing is critical; accidental padding changes would break binary parsing. Several arrays are flexible or pseudo-flexible (`[]` and `[1]`), so consumers must use table sizes/offsets rather than `sizeof` as a complete payload size. Endian-sensitive bitfields appear under `ATOM_BIG_ENDIAN`. Some names contain ABI-preserved typos (`ucNunberOfBytes`, `usRerseved`, `GFX_HAVESTING`, `REGESTER`), so cleanup refactors would be dangerous. Comments occasionally conflict with definitions, notably `GPIO_PIN_CONTROL_PARAMETERS.ucAction` says write means read and read means write despite the preceding macros. Macros like `ATOM_S0_DFP_MASK` are not parenthesized around the full expression, which can be a precedence hazard if reused in larger expressions.
