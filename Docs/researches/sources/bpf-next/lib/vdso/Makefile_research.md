# Research: sources/bpf-next/lib/vdso/Makefile

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/vdso/Makefile`
Purpose: build glue for generic vDSO support data storage. It currently contributes `datastore.o` when `CONFIG_HAVE_GENERIC_VDSO` is enabled.

Important symbols/config: single rule `obj-$(CONFIG_HAVE_GENERIC_VDSO) += datastore.o`. Other vDSO objects are likely built elsewhere; this file only reflects the visible subset.

Dependencies/integration: tied directly to `Kconfig`’s `HAVE_GENERIC_VDSO`. It ensures the shared data-page backend is present when generic vDSO support is compiled.

Risks/study notes: this file is intentionally narrow; do not infer the full vDSO object graph from it alone. In this subset, `datastore.c` is the only build product explicitly wired here.
