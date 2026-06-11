# Research: sources/bpf-next/arch/arm/mm/abort-ev4.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-ev4.S`
Implements `v4_early_abort` for ARMv4 early data aborts by reading FSR/FAR from CP15, fetching the aborted ARM instruction, inferring read vs write from bit 20, and tail-calling `do_DataAbort`. Important symbols are `v4_early_abort`, `uaccess_disable`, and the FSR bit rewrite clearing bits 10/11 before recomputing write state. It depends on CP15 FSR/FAR layout and the common C/assembly abort path behind `do_DataAbort`. Risk/study note: it dereferences user instruction memory during fault handling, so it explicitly accepts recursive fault risk if I-TLB/D-TLB views diverge.
