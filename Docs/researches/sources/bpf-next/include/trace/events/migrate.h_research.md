# Research: sources/bpf-next/include/trace/events/migrate.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/migrate.h`
- Purpose: traces page migration batch results, migration start, and migration PTE install/remove operations.
- Important symbols: exported `MIGRATE_MODE` and `MIGRATE_REASON` enums, `mm_migrate_pages`, `mm_migrate_pages_start`, and `migration_pte` class reused by `set_migration_pte` / `remove_migration_pte`.
- Dependencies/integration: tied to MM migration code and migration PTE mechanics. Risk/study note: batch events aggregate outcomes across multiple pages/THPs/folios, so per-page root cause needs other instrumentation.
