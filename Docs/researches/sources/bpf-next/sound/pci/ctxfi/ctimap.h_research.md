# Research: sources/bpf-next/sound/pci/ctxfi/ctimap.h

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ctimap.h`
- Purpose: declares the generic mapper node and helper APIs.
- Important symbols: `struct imapper { slot, user, addr, next, list; }`, plus add/delete/free function prototypes.
- Integration/study notes: `addr` is the mapper RAM index and `next` forms the hardware chain; consumers should treat list order and `next` programming as coupled.
