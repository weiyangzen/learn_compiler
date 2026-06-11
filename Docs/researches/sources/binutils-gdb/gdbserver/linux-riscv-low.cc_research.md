# Research: sources/binutils-gdb/gdbserver/linux-riscv-low.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-riscv-low.cc`
- Purpose: RISC-V Linux `gdbserver` backend with runtime target-description synthesis, regset-based register transfer, breakpoint-size selection for compressed vs standard instructions, and syscall-catch support.
- Important symbols/config:
  - `riscv_target` chooses a `target_desc` at runtime from `riscv_linux_read_features` / `riscv_create_target_description`.
  - `riscv_regsets[]` defines one GPR regset (`NT_PRSTATUS`) plus three optional FP regsets keyed by F/D/Q-state struct size.
  - `riscv_fill_gregset`/`store_gregset` and FP equivalents use regnames (`zero`, `pc`, `ft0`, `fcsr`) from the dynamic `tdesc`.
  - `low_supports_catch_syscall` and `low_get_syscall_trapinfo` expose syscall trapping via register `a7`.
- Dependencies/integration:
  - Uses `linux-low.h`, `tdesc.h`, `nat/riscv-linux-tdesc.h`, `elf/common.h`, `opcode/riscv.h`.
  - No `usrregs` mapping; register access is entirely regset/tdesc driven.
- Integration role:
  - This backend is runtime-feature-driven instead of static: the chosen tdesc reflects ISA features detected from the inferior LWP.
  - Breakpoint kind selection is architecture-aware, distinguishing compressed and uncompressed trap instructions.
- Risks/study notes:
  - `low_cannot_fetch_register` / `low_cannot_store_register` deliberately `gdb_assert_not_reached`; the backend assumes regset paths cover register I/O.
  - Visible code risk: `breakpoint_kind_from_pc` calls `riscv_insn_length (buf.insn == sizeof (riscv_ibreakpoint))`, which looks like a parenthesization/logic bug if literal.
  - Good example of how newer backends avoid fixed target descriptions and rely on runtime tdesc creation.
