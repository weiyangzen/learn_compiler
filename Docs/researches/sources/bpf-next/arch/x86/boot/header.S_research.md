# Research: sources/bpf-next/arch/x86/boot/header.S

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/header.S`
Defines the x86 boot protocol header, optional PE/COFF EFI stub headers, decompression safety size calculations, setup entry path, and initial real-mode stack/BSS initialization before calling `main`. This is one of the most ABI-sensitive files in the subset: fields like `hdr`, `xloadflags`, `payload_offset`, `init_size`, and EFI handover offsets are consumed by loaders and later boot stages, while the extraction offset math embeds policy about worst-case decompressor expansion.
