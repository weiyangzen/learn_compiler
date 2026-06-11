# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_request.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_request.c`
Purpose: massive request-subsystem test and benchmark file covering mock correctness, live request execution/cancellation, cross-engine ordering, breadcrumb stress, and performance latency/throughput measurement.

Important symbols/configuration: mock tests include `igt_add_request`, `igt_wait_request`, `igt_fence_wait`, `igt_request_rewind`, `mock_breadcrumbs_smoketest`; live tests include NOP/empty request timing, all-engine and sequential-engine execution, parallel-engine stress, cancellation helpers (`__cancel_*`), and live breadcrumb stress; perf tests measure semaphore response, idle/busy dispatch, inter-request/context-switch/preemption/completion latency, plus engine-series/parallel throughput.

Dependencies/integration: deep coupling to `i915_request`, `intel_context`, engine PM, heartbeat control, status page timestamps, spinners, live/mock contexts, `igt_live_test`, runtime PM, and scheduler/request submission internals.

Risks: many tests assume specific engine capabilities (`can_store_dword`, preemption, per-engine timestamps, reset support). Wedge/reset paths are intentionally exercised; a regression may leave GT wedged and abort later suites. Performance outputs are informational but use real request machinery.

Study notes: this file is the primary behavioral reference for request lifecycle invariants: submission ordering, fence signaling, cancellation semantics across inactive/active/completed/hung requests, and what latency components i915 considers worth measuring.
