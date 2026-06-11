# Research: sources/binutils-gdb/gdbserver/linux-m68k-low.cc

Source group: `group-000407-f7d6c21a641c`
Grouped report: `Docs/researches/groups/group-000407-f7d6c21a641c_research.md`

## `sources/binutils-gdb/gdbserver/linux-m68k-low.cc`
- Purpose: m68k-specific Linux backend that plugs m68k register layout, PC handling, breakpoint encoding, and optional regset support into `linux_process_target`.
- Important symbols/configuration: `m68k_target` overrides the required arch hooks; `m68k_regmap` maps GDB register numbers to ptrace/user offsets; `m68k_regsets` describes `PTRACE_GETREGS`/`GETFPREGS` transfers when available; `tdesc_m68k` is the target description installed by `low_arch_setup`.
- Breakpoint behavior: software breakpoint opcode is `{0x4E, 0x4F}` with length 2; `low_decr_pc_after_break()` returns 2, so generic Linux code backs PC up by one breakpoint instruction after a trap.
- Register handling: PC uses the generic 32-bit `"pc"` helpers (`linux_get_pc_32bit`/`linux_set_pc_32bit`). `low_cannot_fetch_register` and `low_cannot_store_register` only reject out-of-range register numbers. Regset helpers split general regs and FP regs according to `m68k_num_gregs`.
- Dependencies: generic Linux low layer, generated register description (`init_registers_m68k`, `tdesc_m68k`), optional `sys/reg.h`, ptrace/procfs types, and optional `PTRACE_GET_THREAD_AREA` proc-service TLS support.
- Integration role: this file is mostly declarative glue. The generic Linux backend does the heavy lifting; this backend supplies the ABI-specific pieces needed for register/memory/PC/breakpoint correctness on m68k inferiors.
- Risks: correctness depends on `m68k_regmap` matching the kernel/user layout exactly. There are fallback hard-coded offsets when `PT_*` macros are absent, so portability relies on those constants being right for the supported ABI/kernel headers. `low_breakpoint_at` assumes a 2-byte readable instruction at `pc`.
- Study notes: the key things to compare against generic logic are breakpoint size/decrement behavior and how general vs FP registers are laid out. Those are the main architecture-specific inputs consumed by `linux-low.cc`.
