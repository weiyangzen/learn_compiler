# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/reg.h

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/reg.h`
Purpose: GVT-local register/macro definitions that supplement upstream i915 register headers.

Important symbols/configuration: PCI config offsets (`INTEL_GVT_PCI_SWSCI`, `INTEL_GVT_PCI_OPREGION`), OpRegion offsets/bitfields, flip-event helpers (`SKL_FLIP_EVENT`, `REG_50080*`), masked-bit helpers (`IS_MASKED_BITS_ENABLED`, `GFX_MODE_BIT_SET_IN_MASK`), forcewake register offsets, GMBUS/PCH panel power offsets, TRTT/TRVA helpers, and ring buffer masks.

Dependencies/integration: heavily consumed by `handlers.c`, `opregion.c`, `mmio_context.c`, and config/MMIO emulation code.

Risks: some definitions duplicate or work around upstream i915 changes (`/* XXX FIXME i915 has changed PP_XXX definition */`). If upstream register layouts evolve, this private header can drift.

Study notes: this file is best read as the local semantic glue for registers that GVT needs but cannot rely on from shared headers in stable form.
