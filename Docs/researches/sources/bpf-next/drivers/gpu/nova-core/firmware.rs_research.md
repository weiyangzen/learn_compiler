# Research: sources/bpf-next/drivers/gpu/nova-core/firmware.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/firmware.rs`
- Purpose: central firmware parsing/support module for Falcon and GSP firmwares, including loader helpers, versioned Falcon microcode descriptors, firmware state transitions, module firmware dependency declarations, and ELF section extraction.
- Important symbols: `FIRMWARE_VERSION = "570.144"`, `request_firmware`, `FalconUCodeDescV2/V3`, `FalconUCodeDescriptor`, `FirmwareObject<F, Unsigned/Signed>`, `BinHdr`, `BinFirmware`, `ModInfoBuilder`, inner `elf::elf64_section`.
- Dependencies: kernel firmware loader, typed byte-transmute helpers, chipset enum, Falcon traits.
- Integration role: shared parser layer used by booter/FWSEC/GSP/RISC-V firmware loaders; also centralizes firmware file naming conventions.
- Risks: many parsers trust packed binary headers and rely on careful offset arithmetic; the `Unsigned`→`Signed` type-state model helps, but binary corruption still becomes `EINVAL`-heavy failure modes. Firmware version is hardcoded.
- Study notes: the `FalconUCodeDescriptor` abstraction is key: higher-level loaders can stay mostly version-agnostic.
