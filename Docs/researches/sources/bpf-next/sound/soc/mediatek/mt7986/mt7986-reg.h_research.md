# Research: sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-reg.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-reg.h`
Register/bitfield header for MT7986 audio hardware. It defines AFE IRQ registers, ETDM in/out registers, connection matrix registers, memif buffer/control registers, and helper macros using `BIT()`/`GENMASK()`/shifted constructors like `OUT_SEL_FS(x)` and `IN_CLK_SRC(x)`. Integration role is hardware ABI glue for both the AFE core and ETDM DAI. Study note: compared with older SoCs this header is narrower and focused on one ETDM path plus two memifs, so it is a good entry point for understanding MT7986 routing.
