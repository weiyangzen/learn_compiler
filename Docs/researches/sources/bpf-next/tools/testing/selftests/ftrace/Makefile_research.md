# Research: sources/bpf-next/tools/testing/selftests/ftrace/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/ftrace/Makefile`
Purpose: build/install rules for ftrace selftests.

Important symbols/configuration: declares extended script `ftracetest`, ktap variant, support files `test.d` and `settings`, generated helper `poll`, and cleans `$(OUTPUT)/logs/*`.

Dependencies: `../lib.mk`.

Integration role: this snippet only shows inclusion of `poll` as a compiled utility used by broader ftrace scripts.

Risks: not enough visible context to assess full suite behavior.

Study notes: `all:` is empty because the real work is delegated to `lib.mk` and scripts.
