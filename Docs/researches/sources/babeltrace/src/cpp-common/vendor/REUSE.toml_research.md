# Research: sources/babeltrace/src/cpp-common/vendor/REUSE.toml

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/vendor/REUSE.toml`
Purpose: declares SPDX licensing metadata for vendored third-party code.

Important symbols/configuration: annotates `fmt/*.h` and `fmt/*.cc` as MIT with Victor Zverovich copyright, and `wise-enum/*.h` as BSL-1.0 with Nir Friedman copyright.

Dependencies: REUSE tooling/ecosystem rather than runtime code.

Integration role: supports compliance and provenance tracking for bundled dependencies.

Risks: scope is pattern-based; new vendored files outside the annotated globs would need separate coverage.

Study notes: useful when assessing whether the adjacent vendor directory is locally modified or treated as upstream-imported code.
