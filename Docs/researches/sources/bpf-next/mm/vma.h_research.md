# Research: sources/bpf-next/mm/vma.h

Source group: `group-004020-e47d0b5e8dfb`
Grouped report: `Docs/researches/groups/group-004020-e47d0b5e8dfb_research.md`

## `sources/bpf-next/mm/vma.h`
- Purpose: internal public header for the VMA core, defining operation state structs, merge/munmap descriptors, helper macros, iterator helpers, and function prototypes used across MM code.
- Important symbols: state carriers `vma_prepare`, `vma_munmap_struct`, `vma_merge_struct`, `unmap_desc`; constructor-style macros `VMG_STATE`, `VMG_VMA_STATE`, `UNMAP_STATE`; helpers like `vmg_nomem()`, `vma_pgoff_offset()`, iterator wrappers, mapping classifiers (`is_exec_mapping`, `is_stack_mapping`, `is_data_mapping*`), and MDWE guard `map_deny_write_exec()`.
- Configuration and compatibility: exposes `expand_upwards()` only on `CONFIG_STACK_GROWSUP`; provides `vm_pgprot_modify()` under `CONFIG_MMU`; `vma_is_sealed()` is 64-bit sensitive. The `vm_flags`/`vma_flags` union in `vma_merge_struct` shows an ongoing transition in flag representation.
- Integration role: this is the contract layer for callers that need to prepare a VMA for flag/name/policy/UFFD changes without directly reimplementing split/merge logic. It also provides the compatibility glue for `.mmap_prepare()` descriptors via `compat_set_vma_from_desc()`.
- Risks and study notes: many helpers encode iterator-position assumptions rather than checking them dynamically. The comments are part of the API contract; callers that ignore them can corrupt merge or unmap sequencing. Read this header alongside `vma.c`, not in isolation.
