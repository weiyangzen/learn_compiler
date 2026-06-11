## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`

**Purpose:** JSON PMU event table for Intel Skylake-X uncore cache/home agent (`CHA`) events consumed by Linux `perf` PMU tooling. The chunk is data-only: it maps event names to low-level encodings such as `EventCode`, `UMask`, `Counter`, optional `Filter`, and metadata.

**Important symbols/configuration:** Events are named under `UNC_CHA_*`, with families for CMS/transgress credits, CHA/iMC bypass and reads/writes, core snoops, directory lookup/update, HitMe cache, LLC lookups/victims, snoop filter evictions, snoop responses, ingress/retry queues, TOR inserts/occupancy, and horizontal/vertical mesh ring egress. Common fields are `Unit: "CHA"`, `PerPkg: "1"`, `Counter: "0,1,2,3"` or occupancy-only `Counter: "0"`, plus `Experimental` and `Deprecated` flags. Some events require explicit filters like `Filter: "config1=0x40233"` for TOR opcode-qualified variants.

**Dependencies:** Depends on the `perf` pmu-events JSON format and the Skylake-X uncore CHA PMU encoding model. Hardware interpretation depends on CHA event select/umask bits, counter availability, and `config1` filter programming exposed by perf.

**Integration role:** This file supplies user-facing event aliases for `perf list`, `perf stat`, and related generated PMU tables. It bridges readable names such as `UNC_CHA_TOR_INSERTS.IA_MISS_DRD` to register-level event encodings.

**Risks:** Many entries are marked `Experimental`, so semantics may be unstable or vendor-qualified. Several entries are `Deprecated` and point to replacements. Occupancy events are often restricted to counter `0`, so scheduling them with other counter-0-only events can fail. Some descriptions are visibly truncated in this chunk, and naming is inconsistent in places, e.g. `CRD` vs `CREDITS`, `RSP_WBWB`, and duplicated/odd descriptions. `UNC_CHA_LLC_LOOKUP.*` notes non-standard filtering and says state bits must be selected, so naive use can count nothing.

**Study notes:** Treat each event as `(EventCode, UMask, optional Filter)` rather than as executable logic. Pay close attention to event families: inserts count allocations, occupancy accumulates valid entries per cycle, retries/rejects diagnose queue pressure, and ring/TxR/RxR events expose mesh congestion. The provided chunk is partial and ends mid-entry, so file-level validity cannot be confirmed from this view alone.
