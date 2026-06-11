# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.h`
Declares the interrupt model: `amdgpu_iv_entry`, `amdgpu_irq_src`, `amdgpu_irq_src_funcs`, client/source tables, and the top-level `amdgpu_irq` state embedded in `amdgpu_device`. It also publishes node/AID mapping data used by interrupt decoding.

The important interface is `set()` plus `process()` per source, with `enabled_types` as atomic refcounts per interrupt subtype. Integration role: this header is consumed by all IP blocks that raise or handle interrupts. Study note: `AMDGPU_IRQ_CLIENTID_MAX` comes from `SOC15_IH_CLIENTID_MAX`, so client table sizing is architecture-coupled rather than purely generic.
