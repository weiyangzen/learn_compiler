# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma6_core_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma6_core_regs.h`
- Purpose: auto-generated MMIO definitions for `DMA6_CORE` at base `0x5C0000`.
- Important symbols/configuration: includes engine config, outstanding-depth caps, src/dst base addresses, multidimensional sizes and strides, commit/completion registers, protection and security properties, read/write QoS settings, rate limit config, error capture, status, and debug state.
- Dependencies: macro-only header; functional use depends on separate low-level driver code and hardware bit definitions.
- Integration role: compile-time source of register offsets for DMA6 programming and telemetry.
- Risks: the headers encode only offsets, not meaning or valid value ranges; integration bugs will show up only at runtime against hardware. Wrong-instance use is especially plausible in shared helper code.
- Study notes: keep the distinction clear between `*_CORE` headers for transfer execution and `*_QM` headers for queueing/scheduling around that execution engine.
