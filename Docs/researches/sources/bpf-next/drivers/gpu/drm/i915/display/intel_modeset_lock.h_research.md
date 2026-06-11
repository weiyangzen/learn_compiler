# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_lock.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_lock.h`
Purpose: declarations plus the `intel_modeset_lock_ctx_retry()` macro that packages begin/loop/end around an acquire context. Integration role: ergonomic front-end for the helpers in `intel_modeset_lock.c`. Study note: the comment is important: errors inside the macro body must use `continue`, otherwise cleanup/backoff semantics are bypassed.
