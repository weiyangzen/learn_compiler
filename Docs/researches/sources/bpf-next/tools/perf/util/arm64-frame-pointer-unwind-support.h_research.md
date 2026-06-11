# Research: sources/bpf-next/tools/perf/util/arm64-frame-pointer-unwind-support.h

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/arm64-frame-pointer-unwind-support.h`
- Purpose: declares the AArch64 leaf-frame caller helper.
- Important symbols: `get_leaf_frame_caller_aarch64(struct perf_sample *, struct thread *, int user_idx)`.
- Dependencies/integration: lightweight header for consumers in perf unwind/callchain code.
- Risks/study notes: the declaration uses parameter name `user_idx` while the implementation uses `usr_idx`; only names differ, not the ABI.
