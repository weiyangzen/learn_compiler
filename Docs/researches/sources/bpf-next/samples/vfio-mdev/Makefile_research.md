# Research: sources/bpf-next/samples/vfio-mdev/Makefile

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/vfio-mdev/Makefile`
- Purpose / key symbols: Kbuild entry for four mediated-device samples: `mtty`, `mdpy`, `mdpy-fb`, and `mbochs`.
- Dependencies / integration / risks / study notes: pure build integration; this subset exposes only `mbochs`, `mdpy-defs.h`, and `mdpy-fb.c`.
