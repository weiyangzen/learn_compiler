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

## `sources/binutils-gdb/gprofng/src/hwc_amd_zen4.h`

Purpose: defines the Zen 4 PMU event table `amd_zen4_list[]`, again as symbolic names plus raw perf encodings, but with a broader and more normalized event set than Zen 3.

Important symbols/configuration:
- Same macro pattern as Zen 3: `I(...) -> INIT_HWC(..., (event) | ((umask) << 8), PERF_TYPE_RAW)`.
- Categories cover branch, cache, core, floating point, memory, other, recommended.
- Terminates with `{ NULL, NULL, 0, NULL }`.
- Adds richer grouped/all variants such as `*.all`, more explicit front-end events, and many vector/scalar FP breakdowns.

Dependencies/integration:
- Same dependence on `Hwcentry`, perf raw-event plumbing, and `STXT`.
- Serves as the Zen 4 architecture-specific event registry selected elsewhere by CPU identification logic not shown here.
- The table is designed for name-based lookup and presentation, not computation.

Risks:
- Extensive event surface increases maintenance burden and likelihood of selector mismatches.
- Mixed naming style is visible: `de_dis_ops_from_decoder.any_fp_dispatch` vs `de_dis_ops_from_decoder.disp_op_type.any_integer_dispatch`; callers should not assume a uniform hierarchy.
- Several “all” masks are not full `0xff` and reflect architecture-specific valid-bit subsets; consumers should not normalize masks generically.
- The final formatting shows slightly irregular indentation near the terminator, but no functional issue is visible.

Study notes:
- Compared with Zen 3, Zen 4 exposes more explicit FP taxonomy: by type, width, packed width, and integer SIMD categories.
- Memory-source events distinguish local/near/far/alternate memory, indicating NUMA-aware profiling support in the naming layer itself.
- `ls_not_halted_p0_cyc.p0_freq_cyc` shows Zen 4 tracks reference-frequency cycles separately from raw non-halted cycles.

## `sources/binutils-gdb/gprofng/src/hwc_arm64_amcc.h`

Purpose: provides `arm64_amcc_list[]`, a raw PMU event catalog for an ARM64 AMCC target. It maps symbolic names to raw event numbers and short descriptions.

Important symbols/configuration:
- `I(nm, event, mtr)` uses `INIT_HWC(..., event, PERF_TYPE_RAW)`; no umask packing here.
- Groups are branch, bus, cache, clock, core imp def, exception, instruction, intrinsic, memory, pipeline.
- Contains both architected-style events (`cpu_cycles`, `inst_retired`) and implementation-defined events (`btb_mis_pred`, stall reasons, page-walk hits).

Dependencies/integration:
- Depends on `Hwcentry`, `INIT_HWC`, `PERF_TYPE_RAW`, and `STXT`.
- Data integrates into the same gprofng event-selection path as x86/AMD tables, but ARM encodings are single raw event numbers.

Risks:
- Raw event IDs above standard ARM architectural ranges are implementation-defined; portability across AMCC-derived cores is likely limited.
- Descriptions are concise and sometimes ambiguous about attribution or privilege filtering.
- No alias/recommended layer is present, so user-facing stability depends directly on this raw table.

Study notes:
- The table mixes architectural PMU names with vendor-specific pipeline stall signals, which is useful for both generic profiling and microarchitectural diagnosis.
- Presence of page-walk stage hit events suggests deeper MMU/TLB analysis support than the more minimal ARM tables.

## `sources/binutils-gdb/gprofng/src/hwc_arm_ampere_1.h`

Purpose: declares `arm_ampere_1_list[]`, an event registry for Ampere ARM cores, combining ARMv8 PMUv3 architected events with a large set of Ampere implementation-defined counters.

Important symbols/configuration:
- Same ARM-style `I(nm, event, mtr)` macro with `PERF_TYPE_RAW`.
- Adds many descriptions that explicitly mention `Unit: armv8_pmuv3_0`, preserving perf PMU provenance in help text.
- Sections include branch, bus, cache, core imp def, exception, instruction, intrinsic, memory, pipeline, spe.
- Contains high-value implementation-defined groups: BPU, FSU, IXU, L1/L2 prefetch, MMU walk faults, watchpoint/breakpoint matches.

Dependencies/integration:
- Depends on common counter-registration machinery plus string macros.
- Integration role is broader than a plain event map: it encodes both generic ARM PMU events and Ampere-specific observability features exposed through raw IDs.

Risks:
- Mixed architectural and implementation-defined namespaces may confuse consumers expecting standard ARM semantics.
- Some descriptions expose errata warnings directly (`stall`, `stall_frontend`, `stall_slot_frontend`), so higher-level tooling should avoid blindly recommending those events.
- A few strings appear truncated or terse (`l2c_snoop` -> “Bus request sn”), indicating documentation quality issues.

Study notes:
- This is the richest ARM table in the prompt and likely intended for serious core-performance analysis, not just portability.
- SPE-related counters (`sample_*`) are included directly, unlike some simpler tables.
- The event space uses both small architectural codes and large implementation-defined values like `0xdxxx` and `0x40xx`.

## `sources/binutils-gdb/gprofng/src/hwc_arm_neoverse_n1.h`

Purpose: defines `arm_neoverse_n1_list[]`, a Neoverse N1 event catalog with a smaller, cleaner set of ARMv8 and N1-specific counters.

Important symbols/configuration:
- Uses the same simple raw-event macro pattern as other ARM headers.
- Organizes events by functional domain: bus, exception, general, caches, memory, retired, SPE, speculative operations, stall, TLB.
- Includes L3- and remote-access-oriented counters (`l3d_cache*`, `remote_access`) that are especially relevant on server-class N1 systems.

Dependencies/integration:
- Depends on shared `Hwcentry`/`INIT_HWC`/`STXT` definitions.
- Likely serves as a lower-maintenance server ARM profile compared with the very detailed Ampere table.

Risks:
- Several descriptions in the TLB section look copied from cache wording (`l2d_tlb_rd` described as `L2D cache access, read`), suggesting documentation mismatches.
- No “recommended” abstraction layer; users interact with raw names directly.
- Implementation-defined versus architectural boundaries are not marked beyond description text.

Study notes:
- This table is comparatively conservative: enough for cache/TLB/memory and SPE analysis, without deep front-end or scheduler internals.
- Useful contrast with `hwc_arm_ampere_1.h`: same platform family, much smaller implementation-defined surface.

## `sources/binutils-gdb/gprofng/src/hwc_intel_icelake.h`

Purpose: declares `intelIcelakeList[]`, a large Intel Ice Lake event table encoding raw perf events, extra config registers, PEBS/front-end modifiers, and default sample periods.

Important symbols/configuration:
- `SH(val, n)` is a generic bit-shift helper for composing perf config fields.
- `I(...)` expands directly into designated `Hwcentry` fields rather than calling `INIT_HWC`.
- Fields encoded:
  - `.config`: event, umask, edge, cmask, inv
  - `.config1`: multiplexed use for `offcore_rsp`, `ldlat`, or `frontend`
  - `.val`: default sampling period
  - `.use_perf_event_type = 1`, `.type = PERF_TYPE_RAW`, `.reg_num = REGNO_ANY`
- Includes fixed/general-counter aliases (`inst_retired.any`, `topdown.slots`, `cpu_clk_unhalted.*`) and many offcore-response (`ocr.*`) selectors.

Dependencies/integration:
- Depends on `Hwcentry` layout exposing config/config1/val fields and perf-specific metadata.
- Unlike the AMD/ARM tables, this header fully models Intel multi-register events and precise-load latency qualifiers.
- Integrates with Linux perf raw event interfaces, especially PEBS, offcore response filtering, and Topdown/TMA metrics.

Risks:
- Highest maintenance risk in the prompt: event correctness depends on many bitfields and overloaded `.config1` usage.
- Alias density is high (`decode.lcp`/`ild_stall.lcp`, `icache_data.stalls`/`icache_16b.ifdata_stall`, fixed vs general counter variants), so higher layers must deduplicate semantics.
- Many entries are precise or require special conditions (`Supports address when precise`, `Must be precise`); misuse could silently degrade accuracy.
- Some events encode SNC, PMM, Optane, and remote/local topology assumptions; portability across Ice Lake deployments depends on platform memory configuration.

Study notes:
- This header is effectively a PMU ABI description for Ice Lake, not just a name list.
- Default periods vary widely per event, implying curated sampling behavior rather than a uniform threshold.
- Offcore-response events are the key complexity: event `0xb7` is reused with distinct `config1` filters to express source/topology semantics.

## `sources/binutils-gdb/gprofng/src/i18n.cc`

Purpose: implements locale initialization for gprofng.

Important symbols/configuration:
- `init_locale(char *Path)` is exported with `extern "C"`.
- Calls:
  - `bindtextdomain(PACKAGE_NAME, LOCALEDIR);`
  - `textdomain(PACKAGE_NAME);`
- Includes `config.h` and `i18n.h`.

Dependencies/integration:
- Depends on configure-generated `PACKAGE_NAME` and `LOCALEDIR`.
- Integrates with the `gettext`-based macros declared in `i18n.h`.
- The implementation ignores its `Path` argument; locale directory is compile-time configured.

Risks:
- Unused `Path` suggests either stale API shape or an intentionally ignored runtime override.
- No error handling around `bindtextdomain`/`textdomain`.
- Locale initialization is process-global; callers must coordinate ordering externally.

Study notes:
- This is intentionally minimal glue; all actual translation-site behavior lives in macros and call sites elsewhere.
- `extern "C"` indicates the function is consumed from both C and C++ code.

## `sources/binutils-gdb/gprofng/src/i18n.h`

Purpose: declares the internationalization interface and string-marking macros used across gprofng.

Important symbols/configuration:
- Includes `<libintl.h>`.
- Macros:
  - `GTXT(x)` and `PTXT(x)` call `gettext(x)`.
  - `STXT(x)` and `NTXT(x)` cast literals to `char *` without translation.
- Declares `init_locale(char *Path)` inside optional `extern "C"`.

Dependencies/integration:
- Central dependency for all user-visible strings in the prompt’s PMU tables, which use `STXT(...)`.
- The distinction between translated (`GTXT`/`PTXT`) and non-translated/static (`STXT`/`NTXT`) strings is part of the ABI between data tables and UI code.

Risks:
- `STXT`/`NTXT` cast away constness from string literals, which is unsafe if downstream code ever writes through the pointer.
- The semantics between `GTXT` and `PTXT` are identical here; the naming is documentation-only.
- `Path` in `init_locale` again suggests an interface broader than the current implementation.

Study notes:
- In the PMU headers, `STXT` is used for embedded help strings, meaning those descriptions are not translated at declaration time.
- This header is small but foundational because many static tables depend on its macros compiling in both C and C++.

## `sources/binutils-gdb/gprofng/src/info.h`

Purpose: defines the binary layout for a `.info` section emitted per object file and later aggregated in executables.

Important symbols/configuration:
- `struct info_header`:
  - `endian`, `magic[3]`, `cnt`, `len`, `version`, `phase`, `spare`
- `struct entry_header`:
  - `type`, `len`, `col`, `msgnum`, `line`
- Phase constants:
  - `PHASE_UNKNOWN`, `PHASE_F77`, `PHASE_CC`, `PHASE_CPLUS`, `PHASE_F95`, `PHASE_IROPT`, `PHASE_MAX`
  - `F95_COPYINOUT` special composite value
- Comments specify on-disk ordering, padding to 4-byte multiples, and interpretation of high/low bits for `type` and `msgnum`.

Dependencies/integration:
- Includes `<inttypes.h>` for fixed-width layout.
- This is ABI-relevant source: consumers and producers must agree exactly on field sizes and packing assumptions.
- Integration role is cross-toolchain metadata interchange, not runtime logic.

Risks:
- No explicit packing pragma/attribute; layout depends on normal C struct layout matching the intended serialized format.
- Endianness is described by a field but there is no accessor or conversion helper here.
- `char endian` plus `char magic[3]` is compact, but any reader/writer must preserve exact ordering and 4-byte alignment rules from comments.
- `PHASE_MAX` is `255` while `phase` is `uint16_t`; consumers should not assume only 8-bit storage even though type/msgnum reserve high 8 bits for phase.

Study notes:
- The comments are part of the spec: they define section concatenation semantics, padding, and interpretation of composite fields.
- `type` and `msgnum` both encode “phase in high 8 bits, payload in low 24 bits”, which is the key decoding rule to retain.
