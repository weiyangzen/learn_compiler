# Research: sources/bpf-next/arch/sparc/kernel/una_asm_64.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/una_asm_64.S`
- Purpose: sparc64 unaligned integer load/store helpers with explicit ASI selection and fault-tolerant byte access.
- Important symbols/config: `__do_int_store`, `do_int_load`, `%asi` save/restore, `__ex_table` fixups to `__retl_efault`.
- Dependencies/integration: used by `unaligned_64.c`, which passes decoded ASIs and handles endian swapping around these helpers.
- Risks/study notes: correctness depends on restoring `%asi` on all paths and on the caller matching size/endianness rules. The load helper also supports the widened 64-bit path used by SPARC64 unaligned emulation.
