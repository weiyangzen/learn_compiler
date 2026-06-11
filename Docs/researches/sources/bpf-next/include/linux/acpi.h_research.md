# Research: sources/bpf-next/include/linux/acpi.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acpi.h`
- Purpose: massive central ACPI interface header exposing boot/init, table parsing, namespace/device integration, interrupts, PM, properties, hotplug, and many optional ACPI subsystems, with extensive stubbed fallbacks when `CONFIG_ACPI` is off.
- Important symbols/configuration: core companion/device macros (`ACPI_COMPANION`, `ACPI_HANDLE`), IRQ model enums including `ACPI_IRQ_MODEL_GIC_V5`, table parsing APIs, debugger registration, GSI/IRQ conversion, WMI helpers, `_OSC` capability bits, device-property helpers, probe-table macros, suspend/runtime-PM hooks, GPIO helpers, and many feature-specific config blocks (`CONFIG_ACPI_*`).
- Dependencies/integration: pulls in ACPICA headers, firmware node/property model, driver core, NUMA, PM, GPIO, DMA, IRQ domains, and architecture-specific ACPI hooks; exports both runtime APIs and boot-time section-based probing macros.
- Risks: behavior is highly configuration- and architecture-dependent; many helpers degrade to stubs returning `-ENODEV/-ENXIO/0`, so consumers must distinguish “feature absent” from real success; this header also encodes ABI-visible bit definitions for `_OSC` negotiations.
- Study notes: for research, split it mentally into domains: companion/fwnode mapping, table parsing, IRQ/GSI plumbing, resource/property extraction, PM hooks, and optional service libraries. It is too broad to reason about as one API.
