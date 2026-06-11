# Research: sources/bpf-next/arch/loongarch/include/asm/image.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/image.h`
Defines the in-image LoongArch EFI/PE header structure. `struct loongarch_image_header` contains DOS signature bytes, entry/asize/text offset, and PE header offset; `loongarch_header_check_dos_sig()` validates optional `MZ`. Integration is boot image parsing/tooling; study note is that fields are documented as little-endian layout, so consumers must not reinterpret loosely.
