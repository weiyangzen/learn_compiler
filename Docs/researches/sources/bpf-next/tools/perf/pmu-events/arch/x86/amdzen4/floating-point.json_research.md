# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/floating-point.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/floating-point.json`
- Purpose: expanded Zen 4 FP/SIMD retirement taxonomy, much richer than Zen 3, covering x87, scalar/vector FP, SIMD integer, width buckets, packed op types, and dispatch faults.
- Important symbols/config: `fp_ret_x87_fp_ops.*`, `fp_ret_sse_avx_ops.*` including `bfloat_mac_flops`, `fp_ops_retired_by_width.*`, `fp_ops_retired_by_type.*`, `sse_avx_ops_retired.*`, `fp_pack_ops_retired.*`, `packed_int_op_type.*`, and `fp_disp_faults.*`.
- Dependencies/integration/risks: `recommended.json` only directly uses `fp_disp_faults.sse_avx_all`, but this file exposes far deeper workload-characterization data; many subtype `UMask` values are category codes rather than plain bit flags, so “all” versus subtype semantics must be read literally from the table.
