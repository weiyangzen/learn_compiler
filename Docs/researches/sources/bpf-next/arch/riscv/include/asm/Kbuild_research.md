# Research: sources/bpf-next/arch/riscv/include/asm/Kbuild

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/include/asm/Kbuild`
Purpose: lists generated syscall headers and generic asm header mappings for the RISC-V arch include tree.

Important symbols/configuration: `syscall-y += syscall_table_32.h syscall_table_64.h`; `generic-y += ...` mapping many headers to generic implementations.

Dependencies/integration: used by header generation/install logic so arch include paths resolve correctly.

Risks: wrong `generic-y` selection would redirect arch headers incorrectly.

Study notes: useful when tracing why a given `asm/*.h` on RISC-V comes from generic code.
