# Research: sources/binutils-gdb/bfd/coff-riscv64.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-riscv64.c`
- Purpose: minimal PE-only RISC-V 64-bit COFF backend.
- Important symbols/configuration: `RTYPE2HOWTO` always yields `NULL`; `in_reloc_p()` only tests `howto->pc_relative`; the target is declared as `"coff-riscv64-little"`.
- Dependencies: uses `coff/riscv64.h`, `coff/pe.h`, `libiberty.h`, and generic `coffcode.h`.
- Integration role: contributes a COFF/PE target vector with standard jump tables and object-format plumbing, but no architecture-specific relocation implementation.
- Risks: there is no relocation table or lookup logic visible, so relocation-capable operations will be incomplete; `in_reloc_p()` assumes a non-null `howto`, which is notable given `RTYPE2HOWTO` sets `NULL`.
- Study notes: like `coff-loongarch64.c`, this is a target-registration stub. The visible code is more about format presence than functional linker support.
