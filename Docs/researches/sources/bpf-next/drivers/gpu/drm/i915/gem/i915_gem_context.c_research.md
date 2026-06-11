# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_context.c

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_context.c`
Purpose: the core GEM context lifecycle and ioctl implementation: context/proto-context creation, delayed finalization, engine-set construction, VM binding, SSEU setup, persistence/protection policy, close/kill paths, runtime accounting, and VM ioctls. Important symbols include the proto-context machinery (`i915_gem_proto_context`, `proto_context_*`, `finalize_create_context_locked()`), engine builders (`default_engines()`, `user_engines()`), close/kill logic (`context_close()`, `kill_context()`), and the public ioctls (`i915_gem_context_*_ioctl`, `i915_gem_vm_*_ioctl`); dependencies span xarray, RCU, syncobj, PXP, GT/engine/context code, user extension parsing, and VM management. Integration role is central user-kernel scheduling state for i915 GEM; major risks are concurrency and state-machine complexity, especially the dual `context_xa`/`proto_context_xa` lookup model, stale-engine deferred destruction, privilege/policy constraints around protected content and persistence, and engine-extension validation for balanced/bonded/parallel contexts.
