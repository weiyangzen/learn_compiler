# Research: sources/bpf-next/arch/um/kernel/um_arch.h

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/um_arch.h`
Purpose: small header declaring UML arch init hooks. Important symbols: `uml_load_file()`, `uml_dtb_init()`, `read_initrd()`. Dependencies: `CONFIG_OF` controls whether `uml_dtb_init()` is real or stubbed inline. Integration role: shared interface for `um_arch.c` and any init code needing DT/initrd helpers. Risks/study notes: minimal, but the inline stub hides DTB absence behind config rather than runtime checks.
