# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc.h`
- Purpose/integration: Master GuC state structure and the inline control surface used throughout the i915 GT/uc stack.
- Key symbols/deps/risks: `struct intel_guc` embeds firmware/log/CT/SLPC/capture state, submission bookkeeping, send-register metadata, GGTT ADS allocations, timestamp tracking, and dead-GuC recovery worker state. The header shows the breadth of GuC coupling: scheduling, CT transport, TLB invalidation, error capture, and ADS all converge here, so field ownership and lock domains (`irq_lock`, `send_mutex`, `submission_state.lock`) are critical study points.
