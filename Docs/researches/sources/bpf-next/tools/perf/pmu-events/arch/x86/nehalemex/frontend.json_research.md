# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/frontend.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/frontend.json`
Defines a very small Nehalem EX frontend/decode subset. It tracks decoded macro instructions, decoded macro fusions, and decoded two-uop instructions.

Important symbols are `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`, all exposed through simple `EventCode`/`UMask` descriptors on counters `0-3`. There are no PEBS, MSR, or counter-mask complications here.

Integration role: this file isolates a few frontend-specific metrics instead of embedding them into the much larger pipeline catalog. Risk is low, but the narrow scope means it should be correlated with broader decode/uop stall data from the pipeline file rather than used alone. Study note: these are useful for decode mix characterization, not full frontend diagnosis.
