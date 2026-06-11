# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gsc.c

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gsc.c`
- Purpose: initializes and tears down GSC/HECI auxiliary devices, optional GSC LMEM backing, IRQ descriptors, and GT-side IRQ dispatch for the Graphics Security Controller.
- Important symbols/configuration: `struct gsc_def` tables for DG1 and DG2, `gsc_init_one()`/`gsc_destroy_one()`, `gsc_ext_om_alloc()` for extended operational memory, `gsc_irq_init()`, and `intel_gsc_irq_handler()` which maps GT interrupt bits to per-interface IRQ handling.
- Platform behavior: only tile 0 is initialized; HECI1 is skipped if `!HAS_HECI_PXP`; DG2 HECI1 gets a 4 MiB LMEM buffer; some interfaces can opt into polling via `use_polling`.
- Dependencies: Linux IRQ and auxiliary-device framework, MEI aux-device interface, GEM LMEM object allocation/pinning, GT/HuC notifier hooks, and platform macros like `IS_DG1`, `IS_DG2`, `HAS_HECI_GSC`.
- Integration role: exposes GSC endpoints to the MEI subsystem by creating auxiliary devices backed by PCI BAR subranges and optional LMEM, while the GT interrupt path forwards HECI interface interrupts into generic IRQ handling.
- Risks: resource lifetime is nontrivial. IRQ descs, auxiliary devices, LMEM objects, and HuC notifier registration must unwind in the right order; the code centralizes cleanup in `gsc_destroy_one()` to manage that.
- Study notes: follow one interface at a time. `gsc_init_one()` is the full construction path, and `intel_gsc_irq_handler()` is the only runtime hot path shown here.
