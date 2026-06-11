# Research: sources/bpf-next/arch/riscv/include/asm/asm-extable.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/asm-extable.h`
Defines assembly and inline-asm macros for emitting `__ex_table` entries with RISC-V-specific `type` and packed `data` fields, including uaccess and unaligned-load fixups. Integration depends on `gpr-num.h` register-number macros and MMU presence; the notable ABI detail is the 4-byte alignment plus relative `.long` offsets followed by 16-bit `type` and `data`.
