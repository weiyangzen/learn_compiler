# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/shaders/clear_kernel/ivb.asm

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shaders/clear_kernel/ivb.asm`
- Purpose/integration: Ivy Bridge variant of the same PAVP clear kernel, preserving the same curbe and binding-table contract while using IVB-specific control-flow offsets.
- Key symbols/deps/risks: The overall flow matches the HSW kernel: optional instrumentation, delay loop, dual media block clear, then GRF scrubbing and EOT. Study it as a platform fork rather than a different algorithm; the main risk is silent divergence between nearly duplicated assembly sources.
