# Research: sources/bpf-next/tools/perf/util/arm64-frame-pointer-unwind-support.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/arm64-frame-pointer-unwind-support.c`
- Purpose: provides an AArch64-specific helper to recover the caller of the leaf frame when frame-pointer unwinding is enabled.
- Important symbols: `get_leaf_frame_caller_enabled()` gates the feature on `CALLCHAIN_FP` and LR availability; `get_leaf_frame_caller_aarch64()` temporarily patches missing `PC`/`SP` into `regs_dump`, runs `unwind__get_entries()`, then returns either caller/callee depending on `callchain_param.order`.
- Dependencies: uses perf callchain/unwind infrastructure, `perf_sample__user_regs()`, and arm64 perf register numbering from `arch/arm64/.../perf_regs.h`.
- Integration role: fills a gap in unwinding when the leaf frame’s caller is not directly available from recorded registers.
- Risks/study notes: it mutates `sample` register state in place and restores it after unwind, so callers depend on that restoration path; the function returns `ret` on error even though the type is `u64`, so negative unwind errors become unsigned values unless the caller treats `0`/non-zero carefully.
