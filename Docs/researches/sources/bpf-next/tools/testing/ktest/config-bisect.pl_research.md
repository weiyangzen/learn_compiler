# Research: sources/bpf-next/tools/testing/ktest/config-bisect.pl

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/ktest/config-bisect.pl`
- Purpose: bisect Kconfig differences between known-good and known-bad configs by iteratively generating intermediate `.config` states.
- Important symbols: config parsing/comparison helpers, `make_oldconfig()`, `process_new_config()`, `run_config_bisect()`, `.tmp` checkpoint files, support for `-l`, `-b`, `-r`.
- Dependencies: Perl, writable kernel tree/build dir, working `make olddefconfig`/fallbacks, interactive stdin for overwrite prompts unless reset flag is used.
- Integration role: automation around config-space bisection for build/boot/test regressions.
- Risks: destructive to target `.config` in the build dir; dependency handling is heuristic because Kconfig may rewrite requested changes; script is large and imperative with many global hashes.
- Study notes: the core technique is “start from one config and replace about half the differing symbols with values from the other, then re-normalize with oldconfig.”
