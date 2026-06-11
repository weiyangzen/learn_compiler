# Research: sources/bpf-next/sound/soc/amd/raven/chip_offset_byte.h

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/raven/chip_offset_byte.h`
- Purpose: generated-style register map for ACP3.0 blocks, defining absolute byte offsets for DMA, AXI2AXI ATU, clock/reset, interrupt, SoundWire, audio buffers, TDM, Azalia, and scratch registers.
- Important symbols/config: `mmACP_*` namespace, especially `mmACP_EXTERNAL_INTR_*`, `mmACP_*_RINGBUF*`, `mmACP_I2STDM_*`, `mmACP_BTTDM_*`, `mmACP_SCRATCH_REG_*`.
- Dependencies/integration: forms the low-level ABI consumed by all Raven driver code through `acp3x.h`.
- Risks/study notes: there is no logic here, but the rest of the stack depends on these values exactly; this is the key source when checking whether DMA setup or IRQ routing uses the correct hardware register.
