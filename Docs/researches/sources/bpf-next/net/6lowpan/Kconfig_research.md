# Research: sources/bpf-next/net/6lowpan/Kconfig

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/net/6lowpan/Kconfig`
- Purpose: configuration surface for the subsystem. `6LOWPAN` enables the core, `6LOWPAN_DEBUGFS` gates runtime context inspection, `6LOWPAN_NHC` enables next-header/generic-header compression support, and individual RFC6282/RFC7400 codecs are split into separate tristates.
- Integration: depends on `IPV6`; debugfs additionally depends on `DEBUG_FS`; most compression feature symbols default to `y` once `6LOWPAN_NHC` is enabled.
- Risks/study notes: build/runtime feature matrix is modular rather than monolithic, so header compression support present at runtime depends on which NHC/GHC modules were built and loaded.
