## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cache.json`

**Purpose:** Partial JSON PMU event table for Intel Emerald Rapids uncore cache/CHA events consumed by `perf` PMU event tooling. This chunk defines many `UNC_CHA_*` events, mainly TOR insert/occupancy metrics, writeback push behavior, memory-controller write credit stalls, and XPT prefetch activity.

**Important symbols/configuration:**
- `EventName`: perf-visible metric names such as `UNC_CHA_TOR_INSERTS.REM_ALL`, `UNC_CHA_TOR_OCCUPANCY.IA_MISS_DRD_REMOTE`, `UNC_CHA_WRITE_NO_CREDITS.MC0`, `UNC_CHA_XPT_PREF.SENT0`.
- `EventCode`: hardware event selector, heavily centered on:
  - `0x35` for `UNC_CHA_TOR_INSERTS.*`
  - `0x36` for `UNC_CHA_TOR_OCCUPANCY.*`
  - `0x56` for `UNC_CHA_WB_PUSH_MTOI.*`
  - `0x5a` for `UNC_CHA_WRITE_NO_CREDITS.*`
  - `0x6f` for `UNC_CHA_XPT_PREF.*`
- `UMask`: subevent/filter encoding, sometimes simple bitmasks like `0x1`, `0x40`, `0x80`, and sometimes extended masks like `0xc817fe01` or `0x20e8168240`.
- `Counter`: TOR inserts generally allow `0,1,2,3`; TOR occupancy uses only `0`, implying counter constraint matters for scheduling.
- `Unit`: consistently `CHA`, tying events to uncore cache/home-agent units.
- `PerPkg`: usually `1`, indicating package-level aggregation semantics.
- `Experimental`: many entries are marked experimental; some common IA/IO occupancy events are not.

**Dependencies and integration role:** This file is data, not executable code. It depends on the perf PMU JSON schema understood by Linux `tools/perf/pmu-events` generation/parsing code. Event names, encodings, masks, and counter constraints become available to `perf list` / `perf stat` style tooling for Emerald Rapids systems.

**Visible event groups:**
- `UNC_CHA_TOR_INSERTS.*`: counts successful TOR allocations matching filters such as remote snoops, RRQ/WBQ/PRQ, CXL expander requests, and local/remote target classes.
- `UNC_CHA_TOR_OCCUPANCY.*`: accumulates valid TOR entries per cycle for IA, IO, hit/miss, opcode, memory target, local/remote home, DDR/PMM, and CXL accelerator/expander filters.
- `UNC_CHA_WB_PUSH_MTOI.*`: distinguishes writeback push accepted by LLC versus pushed to memory.
- `UNC_CHA_WRITE_NO_CREDITS.MC0` through `.MC5`: per-memory-controller write credit starvation events.
- `UNC_CHA_XPT_PREF.*`: sent and dropped XPT prefetches, split by path `0`/`1` and drop reason.

**Risks / data quality notes:**
- The chunk begins mid-field (`icDescription`), so this is not independently valid JSON as shown; validity depends on preceding chunk content.
- Several events omit `UMask` despite being subevents, likely relying on implicit/default encodings; parsers must tolerate missing optional fields.
- Some descriptions look truncated or noisy, e.g. repeated trailing `T`, placeholder text like `(on 0?)`, and `BriefDescription` equal to the event name for some CXL local entries.
- Duplicate semantic aliases exist, e.g. `REM_SNPS` and `SNPS_FROM_REM` share `UMask` `0xc001ff08`; tooling/users may see overlapping counters.
- Extended `UMask` values exceed small mask widths, so consumers must preserve full integer/string values without truncation.
- `PortMask` and `FCMask` appear only on select events and are string-encoded hex values; downstream schema handling must treat them as optional.

**Study notes:** The key pattern is that `EventCode` selects the CHA event family, while `UMask` encodes request source, opcode, hit/miss state, target memory type, and locality. `TOR_INSERTS` counts inserted transactions; `TOR_OCCUPANCY` measures residency over cycles and is constrained to counter `0`, so it is closer to pressure/latency analysis than raw request count.
