# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.h`
- Purpose/integration: API surface for GSC proxy initialization, teardown, worker-side request handling, and IRQ entry.
- Key symbols/deps/risks: Exposes `intel_gsc_proxy_init()`, `intel_gsc_proxy_fini()`, `intel_gsc_proxy_request_handler()`, and `intel_gsc_proxy_irq_handler()`. The contract assumes an `intel_gsc_uc` owner with proxy state already embedded.
