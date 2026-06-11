# Research: sources/bpf-next/arch/um/drivers/cow_sys.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/cow_sys.h`
Purpose: thin compatibility layer mapping generic COW helper expectations onto UML memory/file primitives.

Important symbols/configuration: `cow_malloc`, `cow_free`, `cow_printf`, `cow_strdup`, `cow_seek_file`, `cow_file_size`, `cow_write_file`.

Dependencies/integration: included only by `cow_user.c`; delegates to `uml_kmalloc`, `kfree`, and `os_*`.

Risks/study notes: this is effectively a portability shim; any semantic mismatch in `os_*` return conventions propagates directly into COW handling.
