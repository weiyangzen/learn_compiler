# Research: sources/bpf-next/include/linux/io-64-nonatomic-hi-lo.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io-64-nonatomic-hi-lo.h`
- Purpose: fallback 64-bit MMIO accessors for hardware/register layouts that require high-32 then low-32 ordering.
- Important symbols/config: `hi_lo_readq{,_relaxed}` and `hi_lo_writeq{,_relaxed}` split 64-bit values across two 32-bit accesses; `ioread64_hi_lo`, `iowrite64_hi_lo`, and big-endian variants do the same for iomap-style APIs; `readq`/`writeq` and `ioread64`/`iowrite64` are conditionally aliased if not already provided.
- Dependencies/integration/risks/study notes: depends on `linux/io.h` and integer types. Integration point is architecture/device code lacking native atomic 64-bit MMIO. Main risk is choosing the wrong ordering/header for a device register pair; another is assuming atomicity or snapshot consistency when the hardware can change between the two 32-bit operations.
