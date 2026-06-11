# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/interrupt.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/interrupt.c`
Purpose: virtual interrupt model for GVT-g. It emulates guest-visible IMR/IER/IIR/master interrupt register behavior, maps virtual events to interrupt bits/groups, propagates child IRQ state into upstream groups, and injects MSI into the guest via eventfd.

Important symbols/configuration: `intel_gvt_irq_info`, `intel_gvt_irq_map`, `gen8_irq_map`, `intel_vgpu_reg_imr_handler()`, `intel_vgpu_reg_ier_handler()`, `intel_vgpu_reg_iir_handler()`, `intel_vgpu_reg_master_irq_handler()`, `intel_vgpu_trigger_virtual_event()`. `gen8_init_irq()` defines the event-to-bit mapping for GT/DE/PCH/PCU groups and changes behavior for BDW vs gen9+ display IRQ layout.

Dependencies/integration: tied to `interrupt.h` enums/structures, MMIO handler registration in `handlers.c`, MSI state stored in `kvmgt.c` (`vgpu->msi_trigger`), and tracing hooks. Event producers across GVT call `intel_vgpu_trigger_virtual_event()` to surface flips, AUX, vblank, etc.

Risks: model assumes gen8-style hierarchy even for later platforms through reused `gen8_irq_ops`; that works only insofar as register/group mapping stays compatible with the subset used here. INTx support is basically absent downstream, so MSI is the practical path. Bit propagation logic mixes `ISR` and `IIR` depending on upstream group type; mistakes here would silently lose interrupts.

Study notes: the core pattern is “event -> set IIR bit if unmasked -> recompute upstream summary bits -> inject MSI if master permits it.” `update_upstream_irq()` is the main hierarchy reducer. `irq_name[]` is also a quick index of what virtual events GVT chooses to model.
