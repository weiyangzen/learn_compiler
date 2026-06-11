# Research: sources/bpf-next/drivers/usb/dwc2/core.h

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/dwc2/core.h`
Purpose: main internal API and state definition for the DWC2 driver. It defines the driver’s core structs, compile-time stubs, register access helpers, role-specific state, scheduling constants, and function contracts across the DWC2 subsystem.

Important symbols/configuration:
- Core state structs:
  - `struct dwc2_hsotg` is the master device context, carrying hardware registers, params, runtime state, host/gadget sub-state, PM state, role-switch state, and debugfs hooks.
  - `struct dwc2_core_params` defines configurable policy.
  - `struct dwc2_hw_params` records silicon/autodetected capability.
  - Backup structs: `dwc2_gregs_backup`, `dwc2_dregs_backup`, `dwc2_hregs_backup`.
- Gadget-side data structures: `dwc2_hsotg_ep`, `dwc2_hsotg_req`.
- Many `#if IS_ENABLED(CONFIG_USB_DWC2_HOST|PERIPHERAL|DUAL_ROLE)` partitions replace missing subsystems with no-op inlines.
- Register access wrappers `dwc2_readl()/dwc2_writel()` centralize optional byte swapping.
- Scheduling constants (`DWC2_HS_SCHEDULE_*`, `DWC2_LS_SCHEDULE_*`) document bandwidth accounting assumptions.

Dependencies/integration:
- Includes Linux USB, PHY, regulator, OTG, and hardware-register definitions (`hw.h`).
- This header is shared across host, gadget, interrupt, debugfs, and DRD files; nearly every DWC2 file depends on it.
- The compile-time stub model lets common code call host/gadget helpers without pervasive `#ifdef` noise.

Risks:
- `struct dwc2_hsotg` is large and cross-cutting; field misuse can easily couple unrelated subsystems.
- The config-dependent stubs mean successful compilation does not guarantee a code path is meaningful in the active build.
- Byte-swap support in MMIO helpers is global and easy to overlook during register debugging.

Study notes:
- This file is the architectural center of the DWC2 driver; understanding `dwc2_hsotg`, `dwc2_core_params`, and `dwc2_hw_params` gives most of the vocabulary needed for the rest.
- The long field comments are effectively subsystem design notes, especially for host scheduling and gadget endpoint management.
