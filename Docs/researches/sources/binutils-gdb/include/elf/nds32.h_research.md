# Research: sources/binutils-gdb/include/elf/nds32.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/nds32.h`
- Purpose: Large NDS32 ABI header with REL/RELA relocations, GOT/PLT, many relaxation-only relocs, TLS/TLSDESC families, and a dense `e_flags` layout for architecture/configuration/ABI/ELF-version.
- Important config: `EF_NDS_ARCH`, `EF_NDS_INST`, `EF_NDS_ABI`, and `EF_NDS32_ELF_VERSION` partition `e_flags`; feature bits cover FPU, DSP, ZOL, PIC, reduced regs, etc.
- Integration role: This is both the public relocation namespace and the backend’s feature-negotiation contract; many relocs are explicitly marked obsolete yet preserved numerically.
- Risks/study notes: The namespace contains many linker-only relaxation markers from `192+`; emitted relocs and transform markers must be separated. There are visible typos/comments (“CONFUGURAION”, “Encription”), suggesting maintainers should trust numbers/macros more than prose.
