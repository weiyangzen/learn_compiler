# Research: sources/bpf-next/include/linux/net/intel/i40e_client.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net/intel/i40e_client.h`
- Purpose: client interface between the Intel i40e LAN driver and auxiliary clients such as RDMA.
- Important symbols: version macros/structs, `struct i40e_info`, `struct i40e_ops`, `struct i40e_client_ops`, queue/vector structs, `struct i40e_client`, `struct i40e_client_instance`, register/unregister functions.
- Dependencies/integration: binds `net_device`, `pci_dev`, MSI-X, auxiliary bus, virtchnl messaging, and QoS/vector metadata into a client-facing contract.
- Risks/study notes: interface versioning is explicit and should gate compatibility. Several embedded pointers (`qvlist_info`, `msix_entries`, `ops`) imply lifetime coordination between LAN core and client is critical.
