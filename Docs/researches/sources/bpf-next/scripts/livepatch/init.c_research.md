# Research: sources/bpf-next/scripts/livepatch/init.c

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/livepatch/init.c`
Purpose: generic init/exit code for a livepatch kernel module that constructs `struct klp_patch` from linker-emitted extension metadata. Key symbols/functions: global `patch`, `livepatch_mod_init()`, `livepatch_mod_exit()`, use of `klp_find_section_by_name()` on `.init.klp_objects`, per-object allocation/copy into `struct klp_object`/`struct klp_func`, `klp_enable_patch()`. Dependencies: kernel livepatch API/types, module metadata, allocator helpers (`kzalloc_obj`, `kzalloc`, `kfree`). Integration role: runtime bootstrap glue turning compiled patch metadata into livepatch core objects and enabling the patch on module load. Risks/study notes: cleanup path has a likely bug in the inner allocation failure loop (`kfree(objs[i].funcs)` repeated instead of `objs[j].funcs`); otherwise the code is straightforward metadata translation plus ownership cleanup.
