# Research: sources/bpf-next/drivers/pci/controller/pci-hyperv.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-hyperv.c`
- Purpose: Hyper-V paravirtual PCI root-bus frontend implementing protocol negotiation, config-space access via MMIO/hypercalls, dynamic device discovery/ejection over VMBus, MSI domain setup, bridge-window allocation via VMBus MMIO, suspend/resume, and optional config-block side channel.
- Important symbols: 
  - Protocol/message layer: large set of packed message structs, `hv_pci_protocol_negotiation()`, `hv_pci_onchannelcallback()`.
  - Bus/device tracking: `struct hv_pcibus_device`, `struct hv_pci_dev`, state machine `hv_pcibus_state`, ordered workqueue for BUS_RELATIONS/eject processing.
  - Config access: `_hv_pcifront_read_config()` / write switch between direct MMIO window and `HVCALL_MMIO_{READ,WRITE}` path.
  - IRQ/MSI: architecture-specific root-domain hookup (`x86_vector_domain` or arm64 GIC hierarchy), `hv_compose_msi_msg()` asks host to create interrupt translations, `hv_pcie_init_irq_domain()` builds MSI parent domain.
  - Resource flow: `survey_child_resources()`, `prepopulate_bars()`, `hv_pci_allocate_bridge_windows()`, `hv_send_resources_allocated()` / released.
- Dependencies: Deeply tied to Hyper-V/VMBus, hypercall ABI, Linux PCI core/MSI domain APIs, ACPI/OF on arm64, workqueues, and VMBus MMIO allocators.
- Integration role: Presents each Hyper-V vPCI channel as a Linux PCI root bridge with synthetic domain number, dynamically discovered children, and host-mediated interrupt/resource mapping.
- Risks: High concurrency complexity: channel callback, requestor IDs, tasklets, workqueue ordering, and suspend/remove races are all explicitly managed. Several paths protect stack-based completion packets from late callbacks. BAR/resource setup depends on host-reported `probed_bar[]` semantics. Multi-MSI reuse and retargeting are subtle and architecture-dependent.
- Study notes: Read in layers: 1) VMBus protocol structs and negotiation, 2) device-list/workqueue lifecycle, 3) config/MMIO model, 4) MSI composition/retargeting, 5) probe/remove/suspend/resume orchestration. This file is more a virtual bus transport driver than a conventional MMIO PCIe host controller.
