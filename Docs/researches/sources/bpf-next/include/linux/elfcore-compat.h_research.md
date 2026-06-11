# Research: sources/bpf-next/include/linux/elfcore-compat.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/elfcore-compat.h`
Compatibility-layout companion to native ELF core structures. It mirrors `elfcore.h` with 32-bit/compat-sized types (`compat_elf_siginfo`, `compat_elf_prstatus_common`, `compat_elf_prpsinfo`, `compat_elf_prstatus`) and optionally includes `asm/elfcore-compat.h` for arch register-set definitions. Integration is compat core dump generation and ptrace/debugger ABI stability. Dependencies are `linux/compat.h`, `linux/elf.h`, and native core definitions for conceptual parity. Risk is structural drift: comments explicitly warn layouts must match native expectations where intended.
