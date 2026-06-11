# Research: sources/bpf-next/sound/soc/amd/include/acp_2_2_sh_mask.h

Source group: `group-004264-9f94a55703a0`
Grouped report: `Docs/researches/groups/group-004264-9f94a55703a0_research.md`

## `sources/bpf-next/sound/soc/amd/include/acp_2_2_sh_mask.h`
Purpose: bit-mask and shift definitions for ACP 2.2 registers. This is the field-description companion to `acp_2_2_d.h`.

Important symbols/configuration:
- For every important register family there are `__MASK` and `__SHIFT` macros, e.g. `ACP_DMA_CNTL_0__DMAChRun_MASK`, `ACP_SOFT_RESET__SoftResetDMA_MASK`, `ACP_EXTERNAL_INTR_CNTL__DMAIOCMask_MASK`.
- DMA control/status coverage includes channel reset/run/IOC, descriptor indices/counts, transfer counts, and channel error code extraction.
- DSP control fields cover cache window enable/offset/size, clock/reset, runstall, wait mode, vector selection, and debug registers for DSP0-2.
- System-level fields cover DAGB onion/garlic control, error/perf counters, global interrupts, semaphore engine, firmware status, timers, memory power states, scratch registers, and voice wakeup thresholds/status.
- I2S blocks are fully described, including enable bits, clock configuration, FIFO status/masks, DMA enable, component capability, and per-channel settings for `I2SSP`, `I2SMICSP`, and `I2SBT`.

Dependencies and integration role:
- Used with raw MMIO accesses and the address header to assemble/disassemble register values.
- Kernel driver code would typically combine these macros with helpers like `FIELD_PREP`, open-coded shifts, or bit masking during `readl`/`writel`.

Risks:
- The file is mechanically repetitive; copy/paste misuse across channel instances is an obvious maintenance hazard.
- There is no validation that a field belongs to the selected hardware revision or register width.
- Some registers expose both status and ack bits on the same mask; callers must understand write-one-to-clear vs read-only behavior from hardware docs or implementation code.

Study notes:
- The fastest way to use it is by locating the register name from `acp_2_2_d.h`, then matching the same prefix here.
- Repeated per-instance definitions imply strong symmetry across DMA channels, DSP blocks, and I2S ports.
