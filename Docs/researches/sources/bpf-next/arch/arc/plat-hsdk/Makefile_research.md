# Research: sources/bpf-next/arch/arc/plat-hsdk/Makefile

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-hsdk/Makefile`
Purpose: build manifest for HSDK platform support. It always builds `platform.o` within this directory. Integration role is trivial but identifies a single implementation file. Study note: no config guard here because the directory itself is only entered when selected elsewhere.
