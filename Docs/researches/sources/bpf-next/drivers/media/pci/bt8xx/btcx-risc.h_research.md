# Research: sources/bpf-next/drivers/media/pci/bt8xx/btcx-risc.h

Source group: `group-002155-49d3cd7dca29`
Grouped report: `Docs/researches/groups/group-002155-49d3cd7dca29_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/btcx-risc.h`
- Purpose: shared type/prototype header for RISC instruction memory management.
- Important symbols: `struct btcx_riscmem` with `size`, `cpu`, `jmp`, and DMA address; `struct btcx_skiplist`; allocator/free prototypes.
- Dependencies: relies on kernel DMA types and `__le32` from including translation units.
- Integration role: lightweight interface between capture/DMA engines and the allocator in `btcx-risc.c`.
- Risks: header itself is minimal and does not include its own required type headers, so include-order correctness matters.
- Study notes: `jmp` suggests users may maintain a patchable jump slot inside the generated RISC program.
