# Research: sources/bpf-next/drivers/misc/mei/vsc-fw-loader.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/vsc-fw-loader.c`
- Purpose: firmware-loader implementation for Intel Visual Sensing Controller transport, handling silicon identification, firmware image discovery, validation, and staged boot/download.
- Important symbols: image magic constants, ROM/FW packet sizes, image-name formats, command enums, wire structs `vsc_rom_cmd`, `vsc_rom_cmd_ack`, `vsc_fw_cmd`, image container structs `vsc_img`, `vsc_fw_sign`, loader state `struct vsc_fw_loader`, exported `vsc_tp_init()`.
- Dependencies: ACPI for sensor naming (`SID` method), firmware loader API, endian helpers, `vsc-tp.h` ROM transfer API.
- Integration role: this is the bootstrap path called by VSC transport init; it discovers sensor-specific ACE/CFG firmware plus shared CSI firmware, splits them into fragments, pushes the bootloader first, then firmware fragments, then boots the camera firmware.
- Validation logic: checks magic numbers, image counts, image sizes, image-location fields, supported stepping versions, and SKU config sizing; computes simple additive CRC with `vsc_sum_crc()`.
- Risks: many bounds checks are present but image walking is pointer-heavy; additive CRC is protocol-defined but weak; several commands reuse fixed-size buffers and assume firmware honors exact package sizes; sensor name length and lowercase normalization directly affect firmware filename resolution.
- Study notes: the fragment map is explicit and worth tracing; CSI provides bootloader + multiple firmware pieces, ACE contributes vision/config fragments, and SKU config is loaded separately at a fixed address.
