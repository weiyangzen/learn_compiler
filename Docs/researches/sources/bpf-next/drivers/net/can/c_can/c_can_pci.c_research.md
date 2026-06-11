# Research: sources/bpf-next/drivers/net/can/c_can/c_can_pci.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/c_can/c_can_pci.c`
- Purpose: PCI transport wrapper for Bosch C_CAN/D_CAN controllers.
- Important symbols: `struct c_can_pci_data` describes controller type, object count, register alignment, clock frequency, BAR, and optional reset callback; multiple read/write helpers implement 16-bit, 32-bit-aligned, and pure-32-bit access modes; `c_can_pci_probe()` wires those into `struct c_can_priv`.
- Dependencies: PCI core, C_CAN shared core exported helpers, and hardware-specific constants for the Intel PCH variant soft reset.
- Integration role: adapts PCI-discovered devices into the generic C_CAN core by selecting the right register map/access functions and clock rate.
- Risks: correctness depends on picking the right `reg_align` mode per device. Probe uses MSI opportunistically. Resource management is manual and must unwind in the right order.
- Study notes: most of the file is bus glue; the interesting part is how it abstracts register alignment differences without changing the shared core.
