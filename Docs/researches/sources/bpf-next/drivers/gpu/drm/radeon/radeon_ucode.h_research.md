# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_ucode.h

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ucode.h`
Defines firmware-size constants for many ASIC blocks plus the packed header layouts (`common_firmware_header`, versioned MC/SMC/GFX/RLC/SDMA headers, and `union radeon_firmware_header`). It also declares the print/validate helpers implemented in `radeon_ucode.c`.

This header is ABI-relevant because the struct layouts mirror on-disk firmware headers. Study notes: endianness conversion is expected at use sites, and the fixed `raw[0x100]` union member documents the expected header footprint.
