# Research: sources/bpf-next/arch/powerpc/boot/zImage.coff.lds.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/zImage.coff.lds.S`
Purpose: linker script for COFF/XCOFF-style zImage layout. Key symbols: `_start`, `_dtb_start/end`, `_vmlinux_start/end`, `_initrd_start/end`, `_end`. Dependencies: linker section names emitted by build pipeline. Role: orders text/data/embedded blobs for the COFF packaging path. Risks/study: sections like `.kernel:vmlinux.strip` are ABI between build tools and runtime code.
