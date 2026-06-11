# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.h`
- Purpose: small public interface for PCI-layer helpers and board-revision mapping.
- Important symbols/config: `struct aq_board_revision_s`; exported IRQ helpers and PCI driver registration functions.
- Dependencies/integration: included by NIC and bus code to connect PCI discovery with NIC/hardware abstractions.
- Risks/study notes: header is thin; most meaning comes from how `aq_pci_probe_get_hw_by_id` populates ops/caps and how IRQ helpers interact with `aq_nic_s`.
