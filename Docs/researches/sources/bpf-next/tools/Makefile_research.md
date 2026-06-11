# Research: sources/bpf-next/tools/Makefile

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/Makefile`
- Purpose: top-level build/install/clean dispatcher for userspace tools in the kernel tree.
- Important symbols/configuration: exports `srctree`/`objtree`, includes `scripts/Makefile.include`, defines `help`, per-subdir descend rules, `all`, `install`, and `clean`.
- Dependencies: the shared `descend` macro from included makefiles; tool subdirectories matching rule names.
- Integration role: central entry point for building all or selected tools, including `tools/accounting`.
- Risks: some targets use custom layouts (`perf`), so consistency depends on special-case rules staying aligned with subdir expectations.
- Study notes: this is infrastructure only; no tool-specific logic beyond directory dispatch.
