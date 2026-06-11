# Research: sources/bpf-next/include/linux/sched/coredump.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/coredump.h`
Purpose: small helper API around `mm_struct` dumpability state. It defines suid-dump policy constants and typed accessors over encoded `mm` flags.
Key symbols: `SUID_DUMP_*`, `__mm_flags_get_dumpable()`, `__mm_flags_set_mask_dumpable()`, `set_dumpable()`, `__get_dumpable()`, `get_dumpable()`.
Integration / risks / study notes: implementation assumes dumpable bits live in the first `mm` flags word, so it is tightly coupled to `mm_types` internals. Callers checking privilege transitions must compare against `SUID_DUMP_USER`, not treat dumpability as boolean.
