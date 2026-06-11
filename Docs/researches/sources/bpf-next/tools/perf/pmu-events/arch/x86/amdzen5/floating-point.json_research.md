# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/floating-point.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/floating-point.json`
Purpose: Zen 5 FP/SIMD/MMX packed-op event catalog, exposing counts by ISA family, width, and operation class.

Important symbols/configuration: the file is organized into layered views: legacy x87 (`fp_ret_x87_fp_ops.*`), SSE/AVX FLOPs (`fp_ret_sse_avx_ops.*`), width (`fp_ops_retired_by_width.*`), scalar/vector type (`fp_ops_retired_by_type.*`), integer SIMD type (`sse_avx_ops_retired.*`), packed FP width/type (`fp_pack_ops_retired.*`), packed integer width/type (`packed_int_op_type.*`), and FP dispatch faults (`fp_disp_faults.*`).

Dependencies/integration: `recommended.json` references `fp_disp_faults.sse_avx_all` as `sse_avx_stalls`. The rest are standalone performance event names available to perf tooling.

Risks: many `UMask` values are encoded as grouped class selectors rather than orthogonal bits, so “all” counters are not always the OR of independent primitives in an intuitive way. Terminology mixes “ops” and “flops”; users need to track whether counts represent uops, instructions, or weighted FLOPs.

Study notes: this is best read as multiple orthogonal taxonomies over the same execution domain. Pick one taxonomy per analysis axis: width, type, ISA family, or fault class.
