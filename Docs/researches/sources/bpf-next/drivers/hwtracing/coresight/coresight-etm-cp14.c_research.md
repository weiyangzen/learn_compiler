# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-cp14.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-cp14.c`
- Purpose: CP14 register access shim for older ETM implementations, mapping generic ETM register offsets to architecture-specific CP14 access macros.
- Important symbols: `etm_readl_cp14()` and `etm_writel_cp14()` are large switch dispatchers covering control, address comparator, counter, sequencer, external output, context ID, implementation-specific, and power/OS lock registers.
- Dependencies: `asm/hardware/cp14.h` for `etm_read()`/`etm_write()` macros and `coresight-etm.h` for register offset macros like `ETMACVRn()` and `ETMTRACEIDR`.
- Integration role: isolates legacy ETM MMIO-vs-CP14 access differences behind a generic read/write interface used elsewhere in the ETM stack.
- Risks/study notes: unsupported offsets return `-EINVAL`; coverage is entirely manual, so register list drift between ETM headers and this dispatcher is a maintenance risk.
