# Research: sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gp.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gp.c`
- Purpose: parent PCI driver that instantiates two auxiliary devices from one PCI function: one for OTP/EEPROM, one for GPIO/IRQ handling.
- Important symbols/config: local `struct aux_bus_device`, `gp_client_ida` for auxiliary IDs, release callback `gp_auxiliary_device_release()`, probe/remove `gp_aux_bus_probe/remove`, PCI ID table of supported device IDs.
- Dependencies: PCI core, auxiliary bus, resource helpers from `mchp_pci1xxxx_gp.h`, and IRQ vector allocation for the GPIO child.
- Integration role: bridges raw PCI discovery to child drivers by packaging BAR0 start/size and IRQ into `gp_aux_data`.
- Risks: `region_length` is filled with `pci_resource_end()` rather than a length helper, which looks suspicious for consumers expecting size; remove path does not free PCI IRQ vectors explicitly; error unwinding is manual and easy to audit closely.
- Study notes: auxiliary names are `gp_otp_e2p` and `gp_gpio`, producing match strings like `mchp_pci1xxxx_gp.gp_gpio` in the child drivers.
