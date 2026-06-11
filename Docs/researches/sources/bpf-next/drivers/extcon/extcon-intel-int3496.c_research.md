# Research: sources/bpf-next/drivers/extcon/extcon-intel-int3496.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-intel-int3496.c`
- Purpose: ACPI GPIO-driven USB ID extcon helper for Intel `INT3496` devices, plus optional USB mux / VBUS enable toggling.
- Important symbols: `struct int3496_data`, ACPI GPIO mappings for `id`, `vbus`, and `mux`, delayed worker `int3496_do_usb_id()`, and threaded IRQ debounce via `DEBOUNCE_TIME`.
- Integration/deps: ACPI companion support, GPIO descriptors, optional VBUS regulator fallback, extcon state publication for `EXTCON_USB_HOST`, and a platform driver named `intel-int3496`.
- Risks/study notes: it only exposes host-vs-not-host state; there is no separate device-mode extcon signal. VBUS/mux handling is done by changing GPIO direction/output live, which assumes platform GPIO wiring matches the expected semantics.
