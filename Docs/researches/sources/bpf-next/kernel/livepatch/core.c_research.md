# Research: sources/bpf-next/kernel/livepatch/core.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/core.c`
- Purpose/integration: main livepatch control plane. Owns global patch registry (`klp_patches`), `klp_mutex`, sysfs tree under `/sys/kernel/livepatch`, module load/unload hooks, relocation application, patch enable/disable lifecycle, and early/loaded object initialization.
- Key symbols/deps: symbol resolution via `kallsyms_*`/`module_kallsyms_on_each_symbol`; relocation flow `klp_resolve_symbols()` -> `klp_write_section_relocs()` -> `apply_relocate_add()`/`clear_relocate_add()`; object/func graph setup in `klp_init_patch_*`, `klp_init_object_loaded`; transition entrypoints `__klp_enable_patch()`, `__klp_disable_patch()` call into `transition.c` and `patch.c`.
- Risks/study notes: heavy correctness reliance on lock ordering and memory barriers around transition state; dynamic NOP insertion for replace-patches is subtle and easy to leak or misorder; module patching intentionally avoids taking module refs, so cleanup through `klp_module_going()` is critical; sysfs `enabled` only disables or reverses current transition, never re-enables a disabled patch.
