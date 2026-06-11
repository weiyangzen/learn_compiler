# Research: sources/bpf-next/include/linux/kexec_handover.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kexec_handover.h`
- Purpose: API for Kexec Handover Object preservation/restoration across boots, including page/folio/vmalloc preservation and subtree exchange.
- Important symbols: `struct kho_scratch`, `kho_is_enabled()`, `is_kho_boot()`, `kho_preserve_*()`, `kho_restore_*()`, `kho_add_subtree()`, `kho_retrieve_subtree()`, `kho_populate()`.
- Dependencies: physical address/types, folio/page abstractions, `CONFIG_KEXEC_HANDOVER`.
- Integration role: higher-level state handoff layer above raw kexec image loading, allowing selected memory-backed objects and metadata blobs to survive into the next kernel.
- Risks: with config disabled almost everything is stubbed or returns `-EOPNOTSUPP`/`NULL`/`ERR_PTR`, so callers must treat it as optional capability.
- Study notes: fallback prototypes use slightly different integer widths for some page-count parameters than the enabled declarations, which is worth watching when reviewing callers for type assumptions.
