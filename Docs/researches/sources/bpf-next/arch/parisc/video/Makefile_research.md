# Research: sources/bpf-next/arch/parisc/video/Makefile

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/video/Makefile`
Single-object build rule for PA-RISC STI video support. `video-sti.o` is compiled when `CONFIG_STI_CORE=y`.

Its role is purely build integration for the arch video helper. No logic beyond Kbuild gating.
