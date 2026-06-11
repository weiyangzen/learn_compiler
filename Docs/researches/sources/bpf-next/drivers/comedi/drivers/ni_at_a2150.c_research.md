# Research: sources/bpf-next/drivers/comedi/drivers/ni_at_a2150.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_at_a2150.c`
Purpose: ISA Comedi driver for obsolete AT-A2150 analog-input boards, supporting single-shot reads and DMA/IRQ-backed timed acquisition. It handles board-specific clock selection, DMA buffer management, trigger modes, and antialias-filter pipeline latency.

Important symbols/configuration: `CONFIG_REG`, `TRIGGER_REG`, `STATUS_REG`, and `IRQ_DMA_CNTRL_REG` macros define a compact ISA register set. `struct a2150_board` encodes available master clocks and max sample rate per model; `a2150_get_timing()` chooses the nearest legal period and stores the matching clock/divisor bits in `devpriv->config_bits`. `a2150_ai_cmdtest()` validates timer-based scan commands; `a2150_ai_cmd()` programs DMA, trigger mode, clocking, and the special 72-period post-clock-change delay.

Dependencies/integration: Relies on legacy Comedi ISA helpers, `comedi_isadma`, and `comedi_8254`. Async command mode only exists if both IRQ and DMA were successfully allocated in `a2150_alloc_irq_and_dma()`; otherwise only instruction reads are available.

Risks/study notes: `a2150_ai_cmdtest()` checks `cmd->convert_src == TRIG_TIMER`, but Step 1 only allows `TRIG_NOW` for `convert_src`; that branch is effectively dead and suggests a historical mismatch. `a2150_ai_cmd()` accesses `cmd->chanlist[2]` when setting AC coupling for channels 2/3, which is unsafe for short chanlists. The ISR assumes DMA terminal-count interrupts and treats missing `DMA_TC_BIT` as an error.
