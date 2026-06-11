# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds.h

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds.h`
Purpose: public interface for the workaround subsystem.

Important symbols/configuration:
- `intel_wa_list_free()` frees the dynamic WA array and zeroes the descriptor.
- Declares init/apply/verify functions for context WAs, GT WAs, engine WAs, and whitelist programming.

Dependencies:
- Includes `linux/slab.h` and `intel_workarounds_types.h`.
- Forward-declares `drm_i915_private`, `i915_request`, `intel_engine_cs`, `intel_gt`.

Integration role:
- Header used by GT/engine/context code to initialize and consume workaround lists without exposing implementation details from `intel_workarounds.c`.

Risks:
- API is thin; lifecycle correctness depends on callers pairing init/free/apply correctly.
- No inline guards against double-free beyond `intel_wa_list_free()` zeroing the struct.

Study notes:
- This file is mainly an ownership/lifecycle map: context WAs are emitted per request, GT/engine WAs are applied directly, whitelist programming is separate.
