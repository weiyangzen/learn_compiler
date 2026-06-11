# Research: sources/bpf-next/kernel/module/main.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/main.c`
- Purpose: core module loader/unloader implementation covering ELF validation, layout, relocation, symbol resolution, tainting, sysfs/proc-visible lifecycle, init/exit sequencing, and address lookup.
- Important symbols/configuration: global `module_mutex`, `modules` list, `mod_tree`, sysctls `modprobe` and `modules_disabled`, loader pipeline functions `elf_validity_cache_*()`, `layout_and_allocate()`, `simplify_symbols()`, `apply_relocations()`, `post_relocation()`, `load_module()`, `do_init_module()`, `free_module()`, syscalls `init_module`, `finit_module`, `delete_module`, and many exported helpers (`find_symbol`, `find_module_all`, `__module_address`, `module_put`, etc.).
- Integration role: this is the subsystem hub. It consumes helpers from `version.c`, `signing.c`, `strict_rwx.c`, `kallsyms.c`, `sysfs.c`, `tree_lookup.c`, `livepatch.c`, `tracking.c`, `debug_kmemleak.c`, `decompress.c`, and architecture hooks.
- Key mechanics: validates ELF structure before trusting section pointers; rewrites section headers to point into the temp image; encodes destination offsets into `sh_entsize`; allocates final executable/data memory via `execmem`; resolves external symbols against kernel and module exports; transitions module states `UNFORMED -> COMING -> LIVE -> GOING`; uses RCU to protect readers during list/tree updates.
- Risks: this code is full of lifetime and ordering hazards. Duplicate-load handling, RCU synchronization, refcounting, delayed freeing of init memory, namespace/version enforcement, and strict RWX transitions all interact. Many failure labels unwind partially constructed state; these paths matter as much as the success path.
- Study notes: read this file as a pipeline: copy/read -> signature -> ELF validation -> early checks -> allocate/move -> reserve uniqueness -> percpu/unload/sysfs metadata -> symbol/relocation -> finalize protections -> init call -> async init-memory retirement.
