## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`

Partial JSON data for Linux `perf` PMU event definitions targeting Ice Lake Xeon uncore cache/CHA units. The chunk contains event objects consumed as metadata, not executable logic. Each entry maps a symbolic perf event name to hardware selector fields such as `EventCode`, `UMask`, allowed `Counter`, `Unit`, and descriptive text.

Important fields and symbols:
- `EventName`: perf-facing symbolic names, mostly `UNC_CHA_*`, covering CHA queues, snoop traffic, TOR inserts/occupancy, and mesh transgress/egress behavior.
- `EventCode`: hardware event selector, repeatedly used across event families, e.g. `0x35` for `UNC_CHA_TOR_INSERTS.*`, `0x36` for `UNC_CHA_TOR_OCCUPANCY.*`, `0x5C/0x5D` for snoop responses, `0xE0`-`0xE5` for RxR ingress/bypass/starvation, and `0xA2`-`0xA7` for TxR horizontal egress metrics.
- `UMask`: subevent filter. Some are simple bit masks like `0x1`, `0x40`; TOR events use extended masks such as `0xc817fe01`.
- `Counter`: most insert/count events allow `0,1,2,3`; occupancy events shown use only `0`.
- `Unit`: consistently `CHA`, indicating Caching/Home Agent uncore PMU scope.
- `PerPkg`: consistently `1`, so events are package-scoped.
- `Experimental` and `Deprecated`: mark unstable or compatibility aliases. Examples include deprecated `UNC_CHA_TOR_INSERTS.DDR4`, `IA_HIT_LLCPREFCRD`, and several `*_DRAM` aliases pointing to newer `*_DDR` names.

Main event groups visible:
- WBQ reject reasons: `UNC_CHA_RxC_WBQ1_REJECT.*`.
- RxR ingress/transgress metrics: `UNC_CHA_RxR_INSERTS.*`, `OCCUPANCY.*`, `BYPASS.*`, `CRD_STARVED.*`, `BUSY_STARVED.*`.
- Snoop filter and snoop traffic: `UNC_CHA_SF_EVICTION.*`, `UNC_CHA_SNOOPS_SENT.*`, `UNC_CHA_SNOOP_RESP.*`, `UNC_CHA_SNOOP_RESP_LOCAL.*`, `UNC_CHA_SNOOP_RSP_MISC.*`.
- Transgress credit stalls: `UNC_CHA_STALL0_*` and `UNC_CHA_STALL1_*`, split by AD/BL agent, agent index, and transgress number.
- TOR inserts and occupancy: dense `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*` matrices by requester type (`IA`, `IO`), hit/miss, opcode-like request class (`DRD`, `RFO`, `ITOM`, `WCIL`, `WCILF`, etc.), memory target (`DDR`, `PMM`), and locality (`LOCAL`, `REMOTE`).
- TxR horizontal CMS metrics: `UNC_CHA_TxR_HORZ_ADS_USED.*`, `BYPASS.*`, `CYCLES_FULL.*`, `CYCLES_NE.*`.

Dependencies and integration role:
- The file depends on perf’s PMU events JSON schema and parser expectations: string-valued hex fields, known keys like `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, and `Deprecated`.
- It integrates into perf’s generated event tables for x86 Ice Lake Xeon, letting users select these uncore events by name instead of manually programming event code and umask values.
- Hardware semantics are encoded entirely in data; correctness depends on matching Intel uncore PMU definitions.

Risks:
- The chunk begins and ends inside JSON objects, so validity of the full file cannot be determined from this excerpt alone.
- Several descriptions appear copy/paste-heavy or inconsistent, e.g. some “remote” prefetch descriptions still say “local IA,” and one `IA_HIT_SPECITOM` brief says hit while public text says missed.
- Some entries omit `UMask`, likely relying on default qualification behavior; consumers must handle absent masks.
- Deprecated aliases intentionally duplicate masks, which can confuse event discovery unless tooling surfaces `Deprecated`.
- Extended `UMask` values are large and hardware-specific; transcription errors would silently misprogram counters.

Study notes:
- Treat `EventCode` plus `UMask` as the ABI-relevant payload.
- Compare `TOR_INSERTS` vs `TOR_OCCUPANCY`: inserts count successful allocations, while occupancy accumulates valid entries per cycle and is restricted to counter `0` in this chunk.
- Watch naming conventions: suffixes encode source, hit/miss, request opcode, memory type, and local/remote home target.
- `Experimental: "1"` is common here; scripts or documentation may need to distinguish stable events from exploratory ones.
