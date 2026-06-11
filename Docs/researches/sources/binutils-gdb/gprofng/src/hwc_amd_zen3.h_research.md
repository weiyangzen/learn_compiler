# Research: sources/binutils-gdb/gprofng/src/hwc_amd_zen3.h

Source group: `group-000475-77a9df8f4d1b`
Grouped report: `Docs/researches/groups/group-000475-77a9df8f4d1b_research.md`

## `sources/binutils-gdb/gprofng/src/hwc_amd_zen3.h`

Purpose: declares the AMD Zen 3 hardware-counter catalog used by gprofng as a `static Hwcentry amd_zen3_list[]`. Each entry names a user-facing event, provides a metric/help string, and encodes the raw Linux perf event selector.

Important symbols/configuration:
- `I(nm, event, umask, mtr)` wraps `INIT_HWC(...)` and packs `event | (umask << 8)` with `PERF_TYPE_RAW`.
- `HWC_GENERIC` prepends generic counters before Zen 3-specific raw events.
- The table is grouped by comment blocks: branch, cache, core, floating point, memory, other, recommended.
- Sentinel terminator: `{ NULL, NULL, 0, NULL }`.

Dependencies/integration:
- Relies on external `Hwcentry`, `INIT_HWC`, `HWC_GENERIC`, `PERF_TYPE_RAW`, and `STXT`.
- `STXT` descriptions are static strings, so this header couples directly to the i18n/string macro layer.
- Integration role is data-only: gprofng can look up symbolic names and raw encodings for Linux perf-based collection on Zen 3.

Risks:
- Very large hand-maintained table; easy to introduce raw-code or mask mistakes.
- Some entries are aliases/recommendations layered over lower-level events; tooling must avoid double-counting when composing metrics.
- A few descriptions note “use X instead”, which implies deprecated or less-preferred names remain exposed for compatibility.
- Visible typos/inconsistencies (`Instrcution`, `Oops`, mixed naming like `ex_ret_ops` vs `macro_ops_retired`) suggest documentation drift risk.

Study notes:
- The “recommended” section is a curated compatibility layer over raw events.
- Zen 3 uses combined event/umask packing into `config`; there are no extra config registers in this header.
- Some FP events explicitly warn about requiring merge semantics because counts can exceed normal per-cycle increments.
