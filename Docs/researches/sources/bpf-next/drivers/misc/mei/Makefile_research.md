# Research: sources/bpf-next/drivers/misc/mei/Makefile

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/Makefile`
- Purpose: object composition for the MEI subsystem and its subdrivers.
- Important symbols/config: core `mei.o` aggregates `init.o hbm.o interrupt.o client.o main.o dma-ring.o bus.o bus-fixup.o` plus optional `debugfs.o`/`mei-trace.o`; separate modules for `mei-me`, `mei-gsc`, `mei-csc`, `mei-txe`, VSC, HDCP/PXP/GSC proxy, and `mei_lb.o`.
- Dependencies: directly mirrors the Kconfig graph.
- Integration role: shows layering: reusable core bus/client code in `mei.o`, transport backends and client drivers as separate modules.
- Risks: trace object uses `CFLAGS_mei-trace.o = -I$(src)`, so local include coupling matters; optional pieces may change symbol/export requirements.
- Study notes: GSC proxy is built as its own subdirectory module, not into `mei.o`.
