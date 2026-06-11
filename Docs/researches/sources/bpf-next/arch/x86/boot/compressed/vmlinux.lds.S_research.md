# Research: sources/bpf-next/arch/x86/boot/compressed/vmlinux.lds.S

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/vmlinux.lds.S`
Linker script for the compressed kernel image, laying out `.head.text`, compressed payload, text/rodata/data/bss, optional `.sbat`, and optional `.pgtable`, while defining `_head/_end/_pgtable` and related section symbols. Its assertions against `.got`, `.plt`, and runtime relocation sections are especially important: this binary must not depend on dynamic indirection/relocation at runtime, which matches the constraints documented in `misc.h`.
