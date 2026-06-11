# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_request.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_request.c`
Creates and optionally cancels mock requests. `mock_request()` allocates a normal `i915_request` from an `intel_context` and stores a test-only delay field in the enlarged slab object; `mock_cancel_request()` removes the request from a mock engine queue under `hw_lock` and calls `i915_request_unsubmit()` if it had been queued. Dependencies are mock engine internals and request slab layout assumptions; integration role is controllable request objects for scheduler/engine tests. Risk: the comment about slab enlargement is critical ABI knowledge for tests; if the request cache layout changes, the mock extension field becomes dangerous.
