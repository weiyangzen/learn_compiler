# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_ring_submission.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_ring_submission.c`
- Purpose: validates inter-context workaround batch emission in ring-submission mode.
- Important symbols/configuration: `create_wally()` builds a custom WA batch that writes `STACK_MAGIC` into itself. `mixed_contexts_sync()`, `double_context_sync_00()`, and `kernel_context_sync_00()` assert when the WA batch should and should not run across context transitions. `__live_ctx_switch_wa()` temporarily swaps `engine->wa_ctx.vma` with the test batch.
- Dependencies: ring-submission-only context switching, GEM/VMA setup, request waits, engine PM, and flush testing.
- Integration role: checks that WA batches run on user-context switches but not redundantly for kernel-only or same-context reuse. `intel_ring_submission_live_selftests()` gates it on `submission_method <= INTEL_SUBMISSION_RING`.
- Risks: it mutates `engine->wa_ctx.vma` during the test, so cleanup correctness matters. It skips Gen4/5 because `MI_STORE_DWORD` privilege rules would invalidate the probe.
- Study notes: the test is behavioral rather than structural: it verifies *when* the workaround executes, not its actual production contents.
