# Research: sources/bpf-next/include/linux/aer.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/aer.h`
- Purpose: public PCIe AER/DPC reporting structures and helper APIs.
- Important symbols/configuration: severity constants, standard TLP log sizing constants, `struct pcie_tlp_log`, `struct aer_capability_regs`; AER-native helpers are active only with `CONFIG_PCIEAER`, while printing/recovery queueing functions are always declared.
- Dependencies/integration: depends on PCI core types and CPER severity translation.
- Risks: logged TLP header interpretation depends on `header_len` and `flit`; feature-off stubs may silently return generic failure values.
- Study notes: `struct aer_capability_regs` mirrors hardware capability register layout, making it a useful serialization/reporting schema.
