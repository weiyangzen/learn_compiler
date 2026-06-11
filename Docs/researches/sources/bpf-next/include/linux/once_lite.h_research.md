# Research: sources/bpf-next/include/linux/once_lite.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/once_lite.h`
- Simpler “call once” macro family without static-key patching.
- Important symbols/config: `DO_ONCE_LITE()`, `DO_ONCE_LITE_IF()`, and the internal `__ONCE_LITE_IF()` state machine using a static `.data..once` boolean.
- Dependencies/integration: header-only and type-light; meant for cheaper/less optimized single-shot logic.
- Risks/study notes: unlike `DO_ONCE()`, there is no explicit locking or patch-out mechanism here; the semantics are “best effort single execution per call site” driven by a plain static flag. The macro returns the condition value, not whether the function ran.
