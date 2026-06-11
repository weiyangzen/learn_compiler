# Research: sources/bpf-next/scripts/tools-support-relr.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/tools-support-relr.sh`
- Purpose: feature probe script for toolchain support of RELR packed relative relocations across compiler, linker, `nm`, and `objcopy`.
- Important symbols/configuration: compiles a tiny C object, tries linker flags `--pack-dyn-relocs=relr` then `-z pack-relative-relocs`, rejects GNU `nm` behavior if stderr is non-empty on RELR input.
- Dependencies/integration: requires `CC`, `LD`, `NM`, `OBJCOPY`; intended for configure-time/build-time capability detection.
- Risks/study notes: success criteria are behavioral rather than version-based, which is robust, but stderr heuristics are brittle if tool output wording changes.
