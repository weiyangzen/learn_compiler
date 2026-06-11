# Research: sources/bpf-next/drivers/gpu/drm/amd/include/atomfirmware.h

Source group: `group-001572-7c242f0605bc`
Grouped report: `Docs/researches/groups/group-001572-7c242f0605bc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/atomfirmware.h`
- Purpose: ABI header for the SoC15+ ATOM BIOS interface. It defines the binary table layouts, command parameter blocks, capability enums, and scratch-register conventions shared by VBIOS/pre-OS firmware and AMD GPU drivers.
- Important symbols/configuration: `#pragma pack(1)` makes every struct byte-exact; `atom_common_table_header` is the versioned prefix for nearly every table; `atom_rom_header_v2_2`, `atom_master_command_function_v2_1`, and `atom_master_data_table_v2_1` are the main entry points into ROM contents. Large families of versioned tables follow for firmware (`atom_firmware_info_v3_x`), display (`lcd_info_v2_1`, `display_object_info_table_v1_x`, `atom_display_controller_info_v4_x`), integrated/APU system info, SMU, UMC, VRAM, voltage objects, and command argument blocks such as `set_pixel_clock_parameter_v1_7` and `dig_transmitter_control_parameters_v1_6`.
- Dependencies/integration role: includes `atomfirmwareid.h` at the end; conditionally defines integer typedefs for `_H2INC`. This file is the schema the driver must use when parsing VBIOS images, locating command/data tables by offset, and marshalling parameters for firmware command execution.
- Risks: this is highly layout-sensitive code. Packed structs, bitfields (`atom_function_attribute`, several command fields), flexible-array tails, offset-based table walking, and many revisioned variants mean small source changes can silently break binary compatibility. Comments show some tables are version-gated by ASIC generation, so using the wrong struct revision is a real parser hazard.
- Study notes: read it in layers: ROM header and master tables first, then the versioned data tables actually consumed by the driver, then the command parameter structs. Treat comments about offsets and “Don’t change this position” as ABI constraints, not documentation noise.
