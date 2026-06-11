# Research: sources/binutils-gdb/gdb/loongarch-linux-tdep.c

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/loongarch-linux-tdep.c`

- Purpose: Linux/LoongArch OS-ABI layer for GDB. It bridges kernel/core-file register layouts, signal trampolines, syscall decoding, and process-record integration onto the generic LoongArch architecture support from `loongarch-tdep.*`.
- Important symbols:
  - `loongarch_*regset` objects plus `supply_*` / `fill_*` helpers map ELF gregset/fpregset/LSX/LASX/LBT note payloads into GDB’s `regcache`.
  - `loongarch_linux_rt_sigframe_init` and `loongarch_linux_rt_sigframe` describe Linux `rt_sigreturn` trampoline unwinding using fixed offsets in the signal frame.
  - `loongarch_iterate_over_regset_sections` advertises core-file sections: `.reg`, `.reg2`, `.reg-loongarch-lsx`, `.reg-loongarch-lasx`, `.reg-loongarch-lbt`.
  - `loongarch_linux_get_syscall_number` reads syscall ID from `a7`; `loongarch_linux_syscall_next_pc` handles normal syscalls and special `rt_sigreturn`.
  - `loongarch_canonicalize_syscall` is the large native-LoongArch-to-GDB syscall mapping table used by process record.
  - `init_loongarch_linux_record_tdep` hard-codes Linux ABI structure sizes and ioctl/fcntl constants for reversible debugging.
- Dependencies: relies on register-number/constants from `loongarch-tdep.h`, syscall enums from `arch/loongarch-syscall.h`, Linux ABI helpers (`linux_init_abi`, `record_linux_system_call`, SVR4/glibc solib hooks), trap/unwind infrastructure, and XML syscall descriptions.
- Integration role: `loongarch_linux_init_abi` installs Linux-specific behavior into `gdbarch`: solib ops, resolver skipping, TLS fetch, signal unwinder, regset iteration, syscall XML file, syscall-number extraction, and process-record hooks.
- Risks:
  - Signal-frame offsets and many ABI structure sizes are literal constants; kernel ABI drift would silently break unwinding or record/replay accuracy.
  - Regset layout code assumes register numbering and contiguous packing exactly match kernel note formats.
  - Unsupported syscalls are explicitly mapped to `gdb_sys_no_syscall`, limiting replay coverage.
- Study notes: this file is the OS boundary. Compare it with `loongarch-tdep.c` to separate “ISA/ABI calling convention logic” from “Linux kernel/core-file/process-record plumbing”.
