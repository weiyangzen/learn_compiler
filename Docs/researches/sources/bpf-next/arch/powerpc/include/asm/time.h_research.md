# Research: sources/bpf-next/arch/powerpc/include/asm/time.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/time.h`
Purpose: declares PowerPC timebase/decrementer globals, conversion helpers, and per-CPU timer state accessors. Dependencies/integration: uses SPR access (`mfspr/mtspr`), CPU feature checks, VDSO timebase helpers, per-CPU storage, and config hooks for SPLPAR/KVM; risk/study note: `set_dec()` encodes the BookE vs classic PPC off-by-one interrupt semantic, and the duplicated `extern u64 decrementer_max;` is harmless but visible duplication.
