# Research: sources/binutils-gdb/gprofng/src/hwc_amd_zen4.h

Source group: `group-000475-77a9df8f4d1b`
Grouped report: `Docs/researches/groups/group-000475-77a9df8f4d1b_research.md`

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
