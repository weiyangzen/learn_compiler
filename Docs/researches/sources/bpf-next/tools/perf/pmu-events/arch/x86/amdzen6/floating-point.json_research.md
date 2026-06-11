# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/floating-point.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/floating-point.json`
Purpose: Zen 6 FP/SIMD/MMX event catalog, broader than Zen 5 and extended to 512-bit packed operations.

Important symbols/configuration: it keeps the layered structure of Zen 5 but renames families (`fp_ops_ret_by_width`, `fp_ops_ret_by_type`, `fp_sse_avx_ops_ret`, `fp_pack_ops_ret`, `fp_pack_int_ops_ret`) and adds `fp_pack_512b_ops_ret.*` and `fp_nsq_read_stalls.*`. Operation classes now include moves, bfloat, VNNI, and 512-bit categories.

Dependencies/integration: standalone event namespace; likely intended for higher-level metrics, but only `fp_disp_faults.*` obviously mirrors the Zen 5 recommended metric usage pattern within the visible subset.

Risks: there are suspicious visible issues. `fp_ret_sse_avx_ops.packed_double_flops`, `scalar_half_flops`, and `packed_half_flops` all use `UMask: "0xa0"`, which suggests aliasing or a data error. `fp_nsq_read_stalls.fp_prf`, `.k_prf`, `.fp_sq`, and `.all` all share `UMask: "0x0e"`, so the subevent split may be wrong or intentionally collapsed. These deserve verification before relying on them.

Study notes: this file shows the largest cross-generation surface growth. The 512-bit and VNNI additions are the clearest Zen 6 expansion points.
