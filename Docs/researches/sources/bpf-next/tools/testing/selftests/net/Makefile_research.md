# Research: sources/bpf-next/tools/testing/selftests/net/Makefile

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/Makefile`
Top-level build manifest for the networking selftests. It classifies shell/python scripts (`TEST_PROGS`), generated helper binaries (`TEST_GEN_FILES`, `TEST_GEN_PROGS`), YNL-generated artifacts, and BPF object compilation via `bpf.mk`; it also injects headers from `usr/include` and `../`. Integration role is high because this file defines what gets built/run and links per-target extras like `-lcap`, `-lnuma`, `-lpthread`, and `-lcrypto`. Study notes: ordering matters for YNL includes and `bpf.mk`; if a test silently disappears, this manifest is the first place to check.
