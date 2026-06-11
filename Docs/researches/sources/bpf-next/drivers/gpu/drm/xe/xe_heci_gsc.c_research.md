# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_heci_gsc.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_heci_gsc.c`
- Purpose: sets up the GSC/CSC HECI auxiliary device and synthetic IRQ plumbing for MEI-based firmware communication.
- Important symbols/configuration: platform-specific `heci_gsc_def_*` tables choose BAR offset/size and `slow_firmware`; `xe_heci_gsc_init()` picks the definition, allocates irq desc unless polling/survivability boot mode, and registers an auxiliary MEI device; `xe_heci_gsc_irq_handler()` / `xe_heci_csc_irq_handler()` forward GT interrupt bits into `generic_handle_irq_safe()`.
- Dependencies/integration: uses PCI resource 0, Linux auxiliary bus, MEI aux device type, XE platform flags, and survivability mode gating.
- Risks: platform table-driven support means unsupported platforms silently warn and skip; lifecycle depends on `devm_add_action_or_reset`; fake IRQ chip does minimal work and relies on generic irq flow.
