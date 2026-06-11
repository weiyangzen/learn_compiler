# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/uncore-cache.json

Source group: `group-004525-9f3e5907d646`
Grouped report: `Docs/researches/groups/group-004525-9f3e5907d646_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/uncore-cache.json`
- Purpose: raw uncore CBOX/LLC event definitions for Skylake package-level cache lookup and cross-snoop behavior.
- Important fields: `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, and `PerPkg`. `PerPkg: "1"` marks these as package-scoped rather than per-core.
- Key symbols/configuration: `UNC_CBO_CACHE_LOOKUP.*` splits LLC lookups by request type (`ANY/READ/WRITE`) and MESI result (`ES/I/M/MESI`). `UNC_CBO_XSNP_RESPONSE.*` exposes cross-core snoop outcomes. `UNC_CLOCK.SOCKET` is a fixed uncore clock source on `cbox_0`.
- Dependencies: metrics that normalize uncore activity by socket clocks or derive socket frequency need `UNC_CLOCK.SOCKET`; coherence and LLC-hit characterization metrics can build on the cache lookup and snoop-response names exported here.
- Integration role: this file is the uncore cache/coherency substrate for higher-level uncore frequency, LLC residency/lookup, and snoop-related analyses in the Skylake perf event database.
- Risks: only counters `0,1` are available for most CBOX events, so concurrent collection is narrow and likely to multiplex. Package scope also means consumers must normalize correctly across dies/cores instead of treating counts as thread-local.
- Study notes: read the `UMask` values as pre-encoded semantic filters over a shared event code. `READ_MESI`/`WRITE_MESI` are aggregate states; `*_ES`, `*_I`, `*_M` are narrower probes useful for sanity-checking coherence behavior.
