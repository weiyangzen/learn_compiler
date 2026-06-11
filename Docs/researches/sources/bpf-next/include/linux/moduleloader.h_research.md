# Research: sources/bpf-next/include/linux/moduleloader.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/moduleloader.h`
- Architecture hook layer for the generic module loader. Defines relocation, section classification, finalization, and cleanup interfaces that `kernel/module.c` and arch code share.
- Important symbols: `module_elf_check_arch()`, `module_frob_arch_sections()`, `apply_relocate()`/`apply_relocate_add()`, `module_finalize()`, `module_arch_cleanup()`, `module_init_section()`, `module_exit_section()`.
- Integration role: bridges generic ELF/module loading with arch-specific relocation formats and section handling; livepatch gets an extra `clear_relocate_add()` hook.
- Risks/study notes: at least one relocation path must exist per architecture. The fallback stubs return `-ENOEXEC` and log “REL relocation unsupported”, so config/arch mismatches fail late at load time.
