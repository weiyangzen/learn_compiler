# Research: sources/bpf-next/net/hsr/Kconfig

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/Kconfig`
- Purpose: configuration surface for HSR/PRP support and its PRP duplicate-discard KUnit test.
- Important symbols/configuration: `CONFIG_HSR`, `CONFIG_PRP_DUP_DISCARD_KUNIT_TEST`.
- Dependencies/integration: HSR depends on kernel networking support generally; KUnit test depends on `KUNIT` and defaults under `KUNIT_ALL_TESTS`.
- Risks/study notes: help text explicitly warns that this is best-effort standard compliance and not validated for safety-critical deployment.
