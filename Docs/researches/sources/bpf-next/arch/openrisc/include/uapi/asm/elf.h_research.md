# Research: sources/bpf-next/arch/openrisc/include/uapi/asm/elf.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/uapi/asm/elf.h`
- Purpose: userspace ELF ABI definitions for OpenRISC.
- Important symbols: relocation enums `R_OR1K_*`, `elf_gregset_t`, `elf_fpregset_t`, `ELF_ARCH/CLASS/DATA`.
- Dependencies/integration: uses `struct user_regs_struct` from UAPI ptrace; relocation constants feed module loader and toolchains.
- Risks/study notes: keeps old `OR32` aliases for compatibility; declares `ELFDATA2MSB`, reinforcing big-endian user ABI.
