# Research: sources/bpf-next/drivers/usb/host/ohci-spear.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-spear.c`
- Minimal SPEAr platform glue that mostly supplies clock enable/disable around a generic OHCI HCD instance.
- Important symbols/config: private `struct spear_ohci`, probe/remove, PM suspend/resume, OF match `"st,spear600-ohci"`, and `spear_overrides` for `extra_priv_size`.
- Dependencies/integration: DT DMA mask coercion, one clock, `ohci_init_driver()`, `usb_add_hcd()`, and generic resume/suspend core helpers. Risks/study notes: simple by design; the main things to verify are clock lifetime around PM and reliance on default generic reset/start handlers.
