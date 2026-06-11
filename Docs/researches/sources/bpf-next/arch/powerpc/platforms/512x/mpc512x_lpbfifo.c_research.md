# Research: sources/bpf-next/arch/powerpc/platforms/512x/mpc512x_lpbfifo.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/512x/mpc512x_lpbfifo.c`
Purpose: platform driver and exported submission API for the MPC512x LocalPlus Bus FIFO DMA engine front-end. Important symbols: global singleton `lpbfifo`, exported `mpc512x_lpbfifo_submit()`, transfer orchestration in `mpc512x_lpbfifo_kick()`, completion split across `mpc512x_lpbfifo_irq()` and DMA callback `mpc512x_lpbfifo_callback()`, DT `ranges` parsing in `get_cs_ranges()`, and standard platform probe/remove. Dependencies include DMAEngine, DT resource/IRQ parsing, MPC5121 MMIO register layout, and an externally defined `struct mpc512x_lpbfifo_request`. Integration role: clients submit one serialized transfer at a time; the driver derives chip-select routing from the localbus DT node and binds a single DMA channel named `"rx-tx"`. Risks/study notes: design is single-instance and global, read vs write completion semantics differ materially, alignment/BPT validation is strict, and teardown races are mitigated by nulling `lpbfifo.regs` under lock but still rely on disciplined clients.
