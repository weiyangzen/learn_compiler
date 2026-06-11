# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-unwind-long-insn.S

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-unwind-long-insn.S`
Purpose: handcrafted RISC-V assembly to test prologue scanning when undecodable long instructions appear before the real prologue. Important config is `BAD_INSN_LEN` selecting a fake 6-byte or 8-byte opcode via `.byte`, pointer-size-dependent `sd/sw` and `ld/lw`, and exported `bar`/`func`; risk is entirely in unwinder robustness, not execution, because the fake instruction is skipped by `tail 1f`.
