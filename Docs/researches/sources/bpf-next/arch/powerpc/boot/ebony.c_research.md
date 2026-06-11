# Research: sources/bpf-next/arch/powerpc/boot/ebony.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ebony.c`
Purpose: shared Ebony board support. Key symbols: `ebony_flashsel_fixup()`, `ebony_fixups()`, `ebony_init()`, FPGA/flash DT paths, `ebony_mac0/1`. Dependencies: 4xx/44x helpers, MMIO access from `io.h`, DT ops. Role: board-common implementation used by cuboot/treeboot Ebony variants; fixes clocks, RAM, MACs, EBC ranges, and adjusts small-flash `reg` based on FPGA strap state. Risks/study: DT path strings are hardcoded and failures are fatal; the flash address inversion depends on board-specific IBM-endian bit semantics.
