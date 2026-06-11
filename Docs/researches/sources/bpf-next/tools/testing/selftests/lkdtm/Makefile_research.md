# Research: sources/bpf-next/tools/testing/selftests/lkdtm/Makefile

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lkdtm/Makefile`
Purpose: build glue for LKDTM shell-based selftests.

Important symbols/configuration: `TEST_FILES := tests.txt`, `TEST_PROGS := stack-entropy.sh`, `TEST_GEN_PROGS` generated from first column of `tests.txt`, pattern rule installs `run.sh` under each generated test name.

Dependencies: `../lib.mk`, `awk`, `sed`, `install`.

Integration role: turns a single dispatcher script into many per-test executables named after LKDTM triggers.

Risks: generation depends on `tests.txt` syntax and comments being first-column-prefixed `#`; `$(OUTPUT)` must come from `lib.mk`, hence ordering note.

Study notes: build product naming is data-driven from `tests.txt`, not hardcoded in make rules.
