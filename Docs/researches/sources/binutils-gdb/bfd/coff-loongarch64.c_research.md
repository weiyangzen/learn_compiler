# Research: sources/binutils-gdb/bfd/coff-loongarch64.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-loongarch64.c`
- Purpose: minimal PE-only LoongArch64 COFF backend.
- Important symbols/configuration: `pe_loongarch64_std_reloc_howto[]` is empty; `RTYPE2HOWTO` always sets `howto = NULL`; `SWAP_IN_RELOC_OFFSET`/`SWAP_OUT_RELOC_OFFSET` define 32-bit reloc-offset handling; `in_reloc_p()` emits base relocations for non-PC-relative relocations.
- Dependencies: uses `coff/loongarch64.h`, `coff/pe.h`, `libiberty.h`, and generic `coffcode.h`.
- Integration role: provides a `bfd_target` named `pei-loongarch64` with standard COFF/PE jump tables but no actual relocation implementation.
- Risks: relocation lookup/handling is unimplemented, so this backend appears limited to object recognition and generic plumbing; any consumer expecting relocation semantics will hit null howtos.
- Study notes: compare with `coff-riscv64.c`; both are thin target shells that reserve space for future relocation work.
