## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`

This chunk is the tail of a perf PMU events JSON table for Intel Ice Lake Xeon uncore cache/CHA events. It defines event records consumed by perf’s PMU event tooling, with each object mapping a public event name to hardware encoding fields such as `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and descriptive text.

Important symbols are the `EventName` strings, all in the `UNC_CHA_*` namespace. The visible chunk covers CHA Common Mesh Stop traffic and ring activity: horizontal transgress/egrress queue cycles, inserts, NACKs, occupancy, and starvation; vertical egress bypass, ADS use, full/not-empty cycles, inserts, NACKs, occupancy, and starvation; vertical ring in-use counters for AD/AK/AKC/BL/IV/TGC rings; writeback push-to-LLC/memory events; iMC write-credit-empty filters; and XPT prefetch sent/drop counters. Most records are marked `"Experimental": "1"`, `"PerPkg": "1"`, `"Unit": "CHA"`, and support counters `"0,1,2,3"`.

The data is declarative rather than executable. Its integration role is to let perf expose human-readable event aliases and descriptions for Ice Lake Xeon CHA uncore counters, translating names like `UNC_CHA_TxR_VERT_OCCUPANCY0.AD_AG0` into event code/umask pairs such as `0x90/0x1`.

Dependencies are schema-level: perf’s pmu-events generator/parser must accept this JSON shape and fields. Hardware dependency is the Ice Lake Xeon CHA PMU encoding. No code-level imports are visible in this chunk.

Risks and data-quality notes: several descriptions appear inconsistent or copy-pasted. `*_CYCLES_FULL*` descriptions say “Queue Is Full” but public text says “was Not Full.” Some `AKC_AG*` vertical events describe AD or AK ring transactions. `UNC_CHA_TxR_VERT_STARVED1.TGC` has a brief/public description saying `AKC - Agent 0`. `UNC_CHA_WRITE_NO_CREDITS.MC8` through `MC13` omit `UMask`, unlike `MC0` through `MC7`, which may be intentional if encoded elsewhere but is not evident in the chunk. Ring descriptions contain stale platform wording such as “JKT” and malformed phrases like “We really have two rings in --”.

Study notes: treat `EventCode` plus `UMask` as the ABI-relevant hardware selector. The suffixes encode filters: ring type (`AD`, `AK`, `AKC`, `BL`, `IV`, `TGC`), direction/parity (`UP_EVEN`, `DN_ODD`), credit class (`CRD`, `UNCRD`, `ALL`), agent (`AG0`, `AG1`), or memory controller (`MC0` etc.). Because this is a partial chunk, do not assume file-level completeness or uniqueness beyond the visible records.
