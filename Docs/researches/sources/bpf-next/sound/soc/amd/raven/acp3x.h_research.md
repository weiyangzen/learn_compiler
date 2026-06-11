# Research: sources/bpf-next/sound/soc/amd/raven/acp3x.h

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/raven/acp3x.h`
- Purpose: Raven ACP3x local ABI header with constants, stream/device structs, MMIO helpers, and byte-counter helper.
- Important symbols/config: instance IDs `I2S_SP_INSTANCE`/`I2S_BT_INSTANCE`, buffer/period limits, FIFO/memory-window offsets, `struct i2s_dev_data`, `struct i2s_stream_instance`, `rv_readl()/rv_writel()`, `acp_get_byte_count()`.
- Dependencies/integration: includes exhaustive register-offset header `chip_offset_byte.h`; all Raven source files depend on this contract for shared state layout and register access.
- Risks/study notes: `acp_get_byte_count()` ORs high and low 32-bit values rather than shifting high before combine; if the hardware exposes real 64-bit counters, that deserves scrutiny. Access helpers assume callers pass absolute register addresses plus remapped BAR base.
