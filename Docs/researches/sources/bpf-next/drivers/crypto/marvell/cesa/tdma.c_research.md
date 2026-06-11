# Research: sources/bpf-next/drivers/crypto/marvell/cesa/tdma.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/cesa/tdma.c`
- Purpose: reusable TDMA helper layer for CESA cipher/hash drivers.
- Important symbols: descriptor builders `mv_cesa_dma_add_{op,data_transfer,result_op,dummy_launch,dummy_end}`, execution hooks `mv_cesa_dma_step`, `mv_cesa_dma_prepare`, `mv_cesa_tdma_chain`, and completion walker `mv_cesa_tdma_process`.
- Dependencies: `cesa.h` types for request chains, engines, op contexts, and descriptor flags; Linux DMA pools and SG iteration.
- Integration role: owns descriptor allocation/freeing, SRAM-vs-memory address fixups per engine, SW/HW chain linking, and end-of-request detection so higher-level hash/cipher code can queue multi-step DMA programs.
- Risks: queue completion depends on descriptor flag conventions such as `CESA_TDMA_END_OF_REQ`, `BREAK_CHAIN`, and `SET_STATE`; any flag mismatch can misattribute completion or leak descriptors.
- Study notes: `mv_cesa_tdma_process()` is the key handoff from TDMA completion back into algorithm-specific `.process()` and `.complete()` callbacks; `mv_cesa_sg_copy()` is the non-DMA fallback SRAM copy primitive.
