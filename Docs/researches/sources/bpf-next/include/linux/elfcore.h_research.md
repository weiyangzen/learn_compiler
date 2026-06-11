# Research: sources/bpf-next/include/linux/elfcore.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/elfcore.h`
Native ELF core-dump metadata header. It defines `elf_siginfo`, `elf_prstatus_common`, `elf_prstatus`, `elf_prpsinfo`, register-copy helpers (`elf_core_copy_regs()`, `elf_core_copy_task_regs()`), and optional extra-PHDR/data hooks for architectures with gate-DSO dumping. Integration is directly with `fs/binfmt_elf.c` core generation and arch register/fpreg export. Dependencies include task/register access, user ABI time types, and ELF aliases from `linux/elf.h`. Main risks are ABI rigidity (`ELF_PRARGSZ`, fixed `pr_fname[16]`), and the default `BUG_ON(sizeof(*elfregs) != sizeof(*regs))` path, which assumes binary layout identity when arch hooks are absent.
