# Research: sources/binutils-gdb/gdb/i386-linux-tdep.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-linux-tdep.c`
- Purpose: main Linux/i386 ABI implementation for register grouping, signal trampoline recognition, core-note layout, TLS note support, displaced stepping, syscall-number decoding, and process-record syscall modeling.
- Important symbols: `i386_linux_register_reggroup_p`; trampoline detectors `i386_linux_sigtramp_start`, `i386_linux_rt_sigtramp_start`, `i386_linux_sigtramp_p`, `i386_linux_dwarf_signal_frame_p`; `i386_linux_sigcontext_addr`; `i386_linux_write_pc`; giant syscall canonicalization machinery using `i386-syscalls.def`; `i386_linux_record_signal`; `i386_linux_get_syscall_number`; `i386_linux_gregset_reg_offset`; TLS regset helpers; `i386_linux_iterate_over_regset_sections`; `i386_linux_displaced_step_copy_insn`; `i386_linux_init_abi`.
- Dependencies: generic i386 ABI, Linux ABI helpers, glibc/SVR4 solib code, DWARF frame support, XML syscall descriptions, process-record engine, `x86-xstate` support, target descriptions from `arch/i386-linux-tdesc.h`.
- Integration role: registers `GDB_OSABI_LINUX`, expands the register file with `orig_eax` and optional TLS GDT pseudo-registers, defines how Linux core notes are read/written, and wires Linux-specific stepping/recording behavior into gdbarch.
- Risks: highly ABI-sensitive hard-coded offsets and sizes; syscall canonicalization table must stay aligned with generated syscall definitions and recording support; displaced-step hack intentionally mutates copied instruction bytes to avoid syscall-step confusion.
- Study notes: this is the densest file in the set. The key architectural split is between ABI description (`tdep`) and native ptrace mechanics (`nat`). The large `i386_linux_record_tdep` initializer encodes process-record’s structure-size model for 32-bit Linux syscalls.
