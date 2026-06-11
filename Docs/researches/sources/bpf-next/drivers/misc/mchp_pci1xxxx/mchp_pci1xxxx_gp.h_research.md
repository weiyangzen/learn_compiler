# Research: sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gp.h

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gp.h`
- Purpose: shared header for the PCI parent and its auxiliary children.
- Important symbols/config: `struct gp_aux_data_type` carries `irq_num`, `region_start`, `region_length`; `struct auxiliary_device_wrapper` embeds an `auxiliary_device` plus that payload.
- Dependencies: auxiliary bus and basic kernel types.
- Integration role: ABI between the parent PCI driver and the GPIO/OTP auxiliary drivers.
- Risks: minimal typing/validation; consumers must agree on `region_length` semantics and address layout.
- Study notes: there are no register definitions here; child drivers keep their own MMIO maps.
