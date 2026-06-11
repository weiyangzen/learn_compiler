# Research: sources/binutils-gdb/gdb/arm-linux-tdep.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arm-linux-tdep.c`
- Purpose: the main Linux/ARM target-dependent implementation: breakpoint encodings, signal tramp unwinding, corefile regset support, syscall decoding, software/displaced single-step, SystemTap operand parsing, and process-record syscall metadata.
- Important symbols: breakpoint byte arrays for ARM/Thumb/Thumb2 and EABI/OABI, sigreturn/restart trampoline descriptors, `arm_linux_supply_*` / `collect_*` regset handlers, `arm_linux_get_syscall_number`, `arm_linux_software_single_step`, `arm_linux_displaced_step_copy_insn`, `arm_canonicalize_syscall`, `arm_linux_syscall_record`, and `arm_linux_init_abi`.
- Dependencies/integration: pulls together a large slice of GDB infrastructure: tramp frames, regsets, solib handling, auxv, syscall XML, process record, SystemTap parsing, displaced stepping, and ARM instruction-flow helpers. It installs many `gdbarch` methods during OS ABI init.
- Risks/study notes: this file contains many hardcoded kernel/libc/ABI constants and layout assumptions, so drift risk is high. OABI/EABI, ARM/Thumb/Thumb2, old/new signal-frame forms, and kernel-helper/displaced-step cases are all handled separately, making this a high-complexity maintenance hotspot.
