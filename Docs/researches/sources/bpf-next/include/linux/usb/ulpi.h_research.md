# Research: sources/bpf-next/include/linux/usb/ulpi.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/ulpi.h`
Purpose: ULPI transceiver flags and creation helpers. Important symbols: many `ULPI_*` mode/OTG/function-control bits, `devm_otg_ulpi_create()`, optional `ulpi_viewport_access_ops`. Dependencies: USB OTG PHY API and ULPI register definitions. Integration role: gives USB controller/PHY drivers a common way to instantiate ULPI-backed PHYs and choose initial transceiver behavior. Risks: flags are raw register-bit abstractions, so combining incompatible options is easy; CONFIG gating returns `NULL`, not error pointers. Study notes: viewport access ops are only exposed when the dedicated config is enabled.
