# Research: sources/bpf-next/drivers/dma/stm32/stm32-dma3.c

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/stm32/stm32-dma3.c`
- Purpose: DMAengine driver for STM32 DMA3, using hardware linked-list descriptors, richer security/CID controls, and support for slave, cyclic, and memcpy transfers.
- Important symbols: `stm32_dma3_hwdesc`, `stm32_dma3_lli`, `stm32_dma3_swdesc`, `stm32_dma3_chan`, `stm32_dma3_ddata`, `stm32_dma3_dt_conf`; prep helpers `stm32_dma3_chan_prep_hw()` and `stm32_dma3_chan_prep_hwdesc()`, residue helper `stm32_dma3_chan_set_residue()`, and RIF/CID screening via `stm32_dma3_check_rif()`.
- Dependencies: `virt-dma`, DMA pools for descriptor allocation, runtime PM, clk/reset, OF DMA provider registration, and hardware security/semaphore registers.
- Integration role: registers a per-channel DMAengine controller, filters channels dynamically via `dma_request_channel()`, and uses OF arguments to pre-seed channel behavior (`req_line`, FIFO expectation, transfer flags).
- Risks: descriptor layout is tightly ABI-coupled (`__packed __aligned(32)` plus `CLLR` addressing rules); channel availability depends on secure/CID/semaphore state; low-power resume must restore semaphores; the driver may refactor one SG element into multiple hardware LLIs, affecting interrupt cadence and residue interpretation.
- Study notes: separate DT-provided channel policy (`dt_config`) from runtime `dma_slave_config`; `config_set` controls how much memcpy/slave setup is inferred; `TCEM` and linked-list refactoring are key to understanding completion behavior.
