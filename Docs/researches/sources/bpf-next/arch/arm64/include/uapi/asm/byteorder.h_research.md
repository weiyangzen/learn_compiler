# Research: sources/bpf-next/arch/arm64/include/uapi/asm/byteorder.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/byteorder.h`
Purpose: arm64 endianness selection for UAPI.

Important symbols/configuration: includes big- or little-endian Linux byteorder headers based on `__AARCH64EB__`.

Dependencies/integration: foundational UAPI include for networking/filesystem/ioctl structures.

Risks/study notes: simple include switch, but pervasive.
