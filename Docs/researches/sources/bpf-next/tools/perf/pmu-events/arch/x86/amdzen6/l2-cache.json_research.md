# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/l2-cache.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/l2-cache.json`
Purpose: Zen 6 L2 request/result/prefetch/fill-source event catalog, extended with system-bandwidth utilization counters.

Important symbols/configuration: base request/result/prefetch structure is close to Zen 5, but names are shortened in places (`dc_all`, `no_pf_all`, `alt_mem`). New `l2_sys_bw.*` counters expose system bandwidth utilization classes such as local/remote DRAM fill, SCM/CXL fill, NT writes, victims, and total utilization.

Dependencies/integration: these events support the same class of L2 metrics as Zen 5 and add a new system-bandwidth layer. No zen6 recommended file is present here, so the integration formulas are external to this subset.

Risks: `l2_request_g2.all` uses `UMask: "0x40"` even though the group includes a visible `0x20` subevent; that looks inconsistent and may be intentional or erroneous. Source-locality names changed slightly from Zen 5, which affects formula portability.

Study notes: the novel element is `l2_sys_bw.*`; it suggests Zen 6 perf support is moving beyond hit/miss counting into bandwidth characterization.
