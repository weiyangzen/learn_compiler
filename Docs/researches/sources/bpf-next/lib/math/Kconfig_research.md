# Research: sources/bpf-next/lib/math/Kconfig

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/Kconfig`
- Purpose: Kconfig entries for optional math helper libraries and test-facing components under `lib/math`.
- Important symbols/configuration: user-visible tristates are `CORDIC` and `PRIME_NUMBERS`; `POLYNOMIAL` and `RATIONAL` are tristates without prompts, so they are intended to be selected by other config entries rather than directly by users.
- Integration role: controls whether corresponding objects in `lib/math/Makefile` are built as built-ins or modules.
- Risks/study notes: unprompted tristates mean feature reachability depends on other Kconfig select/depends chains not shown here.
