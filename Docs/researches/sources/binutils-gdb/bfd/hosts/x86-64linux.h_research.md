# Research: sources/binutils-gdb/bfd/hosts/x86-64linux.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/x86-64linux.h`
- Purpose: Linux x86-64 proc/core ABI header used by BFD/GDB for ELF core notes, especially mixed 32/64-bit process models.
- Important symbols/configuration: defines aligned `a8_uint64_t`; advertises `HAVE_PRPSINFO32_T`, `HAVE_PRSTATUS32_T`, and `HAVE_PRPSINFO32_T_PR_PID`; declares explicit 32-bit and 64-bit register layouts (`user_regs32_struct`, `user_regs64_struct`), gregset typedefs, and `elf_prstatus32`, `elf_prstatusx32`, `elf_prstatus64`, `elf_prpsinfo32`, `elf_prpsinfo64`.
- Dependencies: glibc/Linux headers `<features.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/procfs.h>`, `<stdint.h>`; uses `elf_siginfo`, `pid_t`, `ELF_PRARGSZ`.
- Integration role: gives BFD/GDB stable local type definitions for note parsing and proc-service emulation without depending on host libc exposing every historical variant.
- Risks: ABI-sensitive structure packing/alignment is critical; comments explicitly say this is for GDB-specific use and not general `/proc` parsing.
- Study notes: `prstatusx32` is the interesting hybrid: 32-bit timeval/process metadata with 64-bit register set, matching Linux x32 ABI needs.
