# Research: sources/binutils-gdb/gdbserver/linux-aarch32-low.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-aarch32-low.cc`
- AArch32/Linux low-level register-set and breakpoint support used directly and also by mixed AArch64 code when debugging 32-bit inferiors.
- Important functionality: fill/store general registers and VFP regsets, register-set descriptors for `PTRACE_GETREGSET`, Thumb/Thumb2/ARM breakpoint detection and encoding, and breakpoint-kind derivation from PC/current CPSR state.
- Depends on ARM architecture constants/macros (`ARM_*`, `IS_THUMB_ADDR`, `thumb_insn_size`), `linux-low.h`, ptrace note types, and target memory access via `the_target`.
- Integration role: provides `regs_info_aarch32` and breakpoint helpers consumed by AArch32-specific paths and by `linux-aarch64-low.cc` when the inferior is 32-bit.
- Risks/study notes: Android/Bionic `<elf.h>` conflict is handled by avoiding inclusion when `ELFMAG0` is already visible; CPSR reserved bits 20-23 are preserved/cleared carefully when moving between regcache and kernel regset.
