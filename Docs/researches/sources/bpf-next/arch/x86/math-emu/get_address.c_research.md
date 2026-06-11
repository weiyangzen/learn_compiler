# Research: sources/bpf-next/arch/x86/math-emu/get_address.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/get_address.c`
- Purpose: Decodes effective addresses for FPU memory operands in 16-bit, 32-bit, VM86, and segmented protected modes.
- Important symbols: `sib()`, `vm86_segment()`, `pm_address()`, `FPU_get_address()`, `FPU_get_address_16()`, register-offset tables, and `FPU_WRITE_BIT`.
- Dependencies/integration: Reads live trap registers, segment descriptors, and instruction bytes via `FPU_get_user`; feeds operand addresses into `math_emulate()` and `load_store.c`.
- Risks/study notes: Segment default selection, write-protection checks, and access-limit calculation are part of the functional behavior. This file is central to correctness for non-flat memory models.
