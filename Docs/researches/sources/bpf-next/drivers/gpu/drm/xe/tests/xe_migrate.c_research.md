# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_migrate.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_migrate.c`
- Purpose: live tests for migration batch execution, clear/copy behavior, and flat-CCS handling during compressed surface moves.
- Important symbols: `xe_migrate_sanity_test()`, `blt_copy()`, `test_clear()`, `test_migrate()`, `xe_validate_ccs_kunit`.
- Dependencies: real migrate engine, batch buffer builder, VM/PT update helpers, fences, BO validation/eviction, flat CCS support.
- Integration role: stress-tests the migration path from command emission up through BO residency and CCS preservation/restoration.
- Risks: highly stateful and hardware-specific; mixes direct batch construction with driver helpers, so failures can come from many layers. Some helper calls depend on internal functions/macros not shown here.
- Study notes: this file covers both “generic migration sanity” and “Xe2 dgfx flat-CCS validation”; they are related but separate concerns.
