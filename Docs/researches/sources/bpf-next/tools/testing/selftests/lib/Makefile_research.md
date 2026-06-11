# Research: sources/bpf-next/tools/testing/selftests/lib/Makefile

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/lib/Makefile`
- Purpose: selftest makefile for `lib/`, intentionally with no generated binaries.
- Key symbols: `TEST_PROGS := bitmap.sh`; `all:` empty to avoid invoking `run_tests` on plain `make`.
- Integration role: thin adapter to `../lib.mk`.
- Risks/study notes: directory is script-only; build expectations come entirely from `lib.mk`.
