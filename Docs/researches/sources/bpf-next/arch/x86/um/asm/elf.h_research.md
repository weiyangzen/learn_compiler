# Research: sources/bpf-next/arch/x86/um/asm/elf.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/elf.h`
Purpose: defines UML x86 ELF ABI hooks for both 32-bit and 64-bit modes. Important symbols: relocation constants, `elf_check_arch`, `ELF_PLAT_INIT`, `ELF_CORE_COPY_REGS`, `ARCH_DLINFO`, `ELF_PLATFORM`, `ELF_HWCAP`. Dependencies: `asm/user.h`, `skas.h`, task register layout macros, `um_vdso_addr` on x86_64. Integration role: core ELF loading/core-dump personality for UML. Risks/study notes: 64-bit path exposes vDSO additional-page plumbing; register-copy macros are ABI-critical for core dumps.
