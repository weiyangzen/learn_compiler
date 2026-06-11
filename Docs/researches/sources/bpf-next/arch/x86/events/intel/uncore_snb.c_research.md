# Research: sources/bpf-next/arch/x86/events/intel/uncore_snb.c

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/uncore_snb.c`
- Purpose: platform backends for mainstream client/server uncore generations from Nehalem/SNB through newer client families, including MSR, PCI IMC, and later MMIO-backed uncore blocks.
- Important symbols/config: large PCI ID tables for IMC detection, generic SNB/NHM/ICL/ADL raw masks and register bases, `intel_uncore_type` definitions for cbox/arb/clock/imc/etc., custom IMC PMU/event init for legacy freerunning counters, and later TGL/ADL/LNL/PTL/NVL MMIO/MSR variants.
- Dependencies: common uncore framework plus discovery helpers for PTL-style dynamic MMIO type construction, PCI config/MMIO mapping, and MSR access.
- Integration role: provides most non-server platform-specific uncore inventories and wiring functions like `snb_uncore_cpu_init()`, `adl_uncore_mmio_init()`, `ptl_uncore_cpu_init()`, etc., which `uncore.c` selects by CPU model.
- Risks: this file mutates shared static `intel_uncore_type` objects at init time for different CPUs, so ordering and reuse matter. It mixes legacy custom PMU behavior (SNB IMC freerunning) with newer generic/discovery-driven paths, which makes assumptions easy to misread.
- Study notes: split into eras: early SNB/NHM MSR PMUs, desktop IMC PCI freerunning support, TGL/ADL/LNL MMIO support, then PTL/NVL modern variants. The IMC custom `event_init` is important because it preserves old user-visible encodings while translating to the framework’s freerunning format.
