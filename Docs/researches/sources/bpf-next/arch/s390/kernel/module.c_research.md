# Research: sources/bpf-next/arch/s390/kernel/module.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/module.c`
Purpose: s390 ELF module relocation/backend logic, including GOT/PLT sizing, relocation application, expoline/alternative/stack-protector finalization, and ftrace trampoline allocation.

Important symbols/configuration: `module_frob_arch_sections()` scans RELA sections to size GOT/PLT and allocates per-symbol `syminfo`; `apply_rela()` handles many s390 relocation classes and lazily materializes GOT and PLT entries; `PLT_ENTRY_SIZE` is 22 bytes; `module_finalize()` applies alternatives, no-spec rewrites, stack protector fixups, and optional ftrace trampoline allocation.

Dependencies: module loader core, `s390_kernel_write` for post-init text writes, `execmem_alloc(EXECMEM_FTRACE)` for ftrace trampolines, alternative patching, no-spec machinery, stack protector arch support.

Integration role: architecture backend for kernel module loading/unloading and late patching; cleanup frees syminfo and ftrace trampoline allocations.

Risks: relocation coverage is broad but still rejects shared-object style relocations (`COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`); PLT generation changes when expolines are active; relocation range checking is manual in `apply_rela_bits()`, so edge cases are architecture-sensitive.

Study notes: read in three passes: sizing (`check_rela`/`module_frob_arch_sections`), relocation write logic (`apply_rela_bits`/`apply_rela`), then post-load finalization (`module_finalize`).
