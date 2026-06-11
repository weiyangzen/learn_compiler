# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.c`
Implements IRQ lifecycle and dispatch: vector allocation, top-half handler, soft workqueues for `ih1/ih2/ih_soft`, per-source registration, enable/disable reference counting, IRQ-domain mapping, and resume-after-reset reprogramming. `amdgpu_irq_dispatch()` decodes an IV entry and routes it to either a domain IRQ, a registered source `process()` callback, or AMDKFD fallback.

Dependencies are Linux IRQ/PCI/runtime-PM APIs plus AMDGPU’s IH ring layer, RAS, and KFD hooks. Integration role is broad: every interrupt-producing IP registers `amdgpu_irq_src` objects here. Risks/study notes: `amdgpu_irq_mask/unmask()` are stubs, so the irqchip exists mainly for domain plumbing; `amdgpu_irq_put()` has RAS-specific semantics that can reject disable attempts; MSI enablement is effectively global/module-param driven.
