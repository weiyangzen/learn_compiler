# Research: sources/bpf-next/drivers/acpi/pci_link.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pci_link.c`
Purpose: ACPI PCI Interrupt Link driver for `PNP0C0F` devices. It discovers `_PRS`/`_CRS` IRQ routing options, programs `_SRS`, tracks link usage, and applies IRQ balancing heuristics.

Important symbols/configuration:
- `struct acpi_pci_link_irq` stores current IRQ, trigger/polarity, resource type, possible IRQs, and initialization state.
- `struct acpi_pci_link` binds ACPI device, IRQ state, list linkage, and `refcnt`.
- Global policy state: `acpi_link_list`, `acpi_link_lock`, `acpi_irq_balance`, `acpi_isa_irq_penalty[]`, `sci_irq`, `sci_penalty`.
- Boot params via `__setup`: `acpi_irq_isa=`, `acpi_irq_pci=`, `acpi_irq_nobalance`, `acpi_irq_balance`.

Dependencies/integration:
- Consumes ACPI methods `_PRS`, `_CRS`, `_SRS`, `_STA`, `_DIS`.
- Registered through `acpi_scan_add_handler(&pci_link_handler)` and syscore resume hook `irqrouter_syscore`.
- Exported service surface is `acpi_pci_link_allocate_irq()` / `acpi_pci_link_free_irq()` for PCI routing code.

Risks:
- Only `index == 0` is supported; multi-entry link devices are explicitly unsupported.
- `_SRS` vs `_CRS` mismatch is tolerated by overriding firmware-reported state, which hides BIOS inconsistencies.
- Penalty-based balancing is heuristic and ISA-aware, not topology-aware; sharing choices may still be poor.
- `free_irq` reference decrement is disabled under `#ifdef FUTURE_USE`, so disable-on-last-user is effectively dormant.

Study notes:
- Resource walkers terminate on first IRQ-like resource with `AE_CTRL_TERMINATE`.
- Initialization path discovers links, logs active/possible IRQs, then proactively calls `_DIS`; actual enablement is lazy on first allocation.
- Resume reapplies IRQs only for initialized, referenced links.
