# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.h`
- Purpose: declarations for the CN20K debugfs init/deinit hooks and context pretty-printers.
- Important symbols: prototypes for NPC debugfs lifecycle and the four `print_*_ctx` helpers; includes `struct.h` and `../mbox.h` for response/context types.
- Dependencies/integration/risk: thin interface consumed by other AF debug code. Minor note: header guard is spelled `DEBUFS_H`, which is harmless but easy to misread.
