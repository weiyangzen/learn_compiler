# Research: sources/bpf-next/security/yama/Makefile

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/yama/Makefile`
Build glue for Yama: `obj-$(CONFIG_SECURITY_YAMA) := yama.o` with `yama-y := yama_lsm.o`. This means the subsystem is a single-object aggregation around `yama_lsm.c`; study note: no auxiliary objects or compat layers are present here.
