# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/virtual-memory.json

Source group: `group-004466-cb64872b90ae`
Grouped report: `Docs/researches/groups/group-004466-cb64872b90ae_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/virtual-memory.json`
- Purpose: Broadwell TLB/page-walk/EPT event catalog for load/store/code translation misses, walk completion and duration, walker cache locality, and TLB flushes.
- Important symbols/configuration: primary families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_CYCLES`, `ITLB.ITLB_FLUSH`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSH.*`. Page-size splits are explicit through `*_4K`, `*_2M_4M`, and `*_1G`; walk-duration events use `UMask 0x10`.
- Dependencies: all three miss families are marked repeatedly with erratum `BDM69`; walker-load events also carry `BDM98`. These are core PMU events with ordinary counters, no extra MSR programming shown.
- Integration role: provides the raw counters needed to separate TLB miss rate, page-walk latency, page size effects, walker-cache locality, and virtualization-related translation overhead.
- Risks: several public descriptions appear copy-adapted and imperfect, so the event names and masks are more trustworthy than prose alone. Because many events are errata-tagged, precise quantitative use should be checked against Broadwell errata guidance.
- Study notes: the file is organized around a consistent ladder: “miss causes walk,” “STLB hit,” “walk completed by page size,” and “walk duration.” `PAGE_WALKER_LOADS.*` then explains where the walker sourced its data, which is the natural next step after observing high walk counts or duration.
