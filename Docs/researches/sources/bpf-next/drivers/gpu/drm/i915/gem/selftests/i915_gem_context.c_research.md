# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_context.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_context.c`
Purpose: live context selftests covering context switch throughput, parallel switching, per-context VM isolation, read-only mappings, shared vs separate address spaces, and SSEU reconfiguration.
Key symbols: `live_nop_switch()` measures empty request/context-switch latency; `live_parallel_switch()` runs per-engine kthread workers; `gpu_fill()`/`cpu_check()` validate huge-object addressing through distinct contexts; SSEU helpers (`emit_rpcs_query`, `__sseu_test`, `__check_rpcs`) validate slice-count programming; `igt_vm_isolation()` probes scratch-page isolation.
Dependencies/integration: depends on `mock_context` helpers, huge fake GEM objects, request throttling, engine PM/reset helpers, spinner infrastructure, register readback batches, and VM scratch behavior.
Risks/study notes: several tests intentionally stress lifetime and request ordering; `throttle()` limits outstanding requests and is important to avoid false failures from queue depth; SSEU tests are gen9+ and reset-sensitive; VM-isolation logic assumes scratch mappings are distinct and unobstructed at random offsets.
