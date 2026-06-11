# Research: sources/elfutils/libcpu/x86_64_disasm.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libcpu/x86_64_disasm.c`
- Purpose: thin wrapper that specializes the shared i386 disassembler for x86-64.
- Important symbols/config: preprocessor remaps `i386_disasm` to `x86_64_disasm`, sets `DISFILE`, `MNEFILE`, and defines `X86_64` before including `i386_disasm.c`.
- Dependencies: compile-time inclusion of generated/architecture-specific decode tables `x86_64_dis.h` and `x86_64.mnemonics`.
- Integration role: reuse-through-inclusion pattern keeps i386/x86-64 decode logic centralized while swapping tables and target-specific conditionals.
- Risks: heavy macro/include specialization can hide symbol origin and complicate debugging; correctness depends on the included shared file honoring these macros consistently.
- Study notes: this file itself has no runtime logic; the real behavior lives in the included `i386_disasm.c`.
