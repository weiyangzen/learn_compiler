# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hnae3.h

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hnae3.h`
- Purpose: core interface header for the HNS3 AE/client framework. It defines the shared object model between PCI device code, NIC/RoCE clients, queue objects, capability discovery, reset flows, DCB hooks, and debugfs command plumbing.
- Important symbols: `struct hnae3_ae_ops` is the central vtable for hardware-specific behavior; `struct hnae3_handle` is the per-client attachment point and carries `kinfo`/`rinfo`; `struct hnae3_ae_dev` represents the AE device and owns `dev_specs`, `caps`, `flag`, and `ops`; `struct hnae3_dcb_ops` exposes DCBNL callbacks; capability bits in `enum HNAE3_DEV_CAP_BITS` drive feature gating across the driver.
- Configuration/ABI details: device IDs, version constants (`V1/V2/V3`), firmware-version field masks, queue/vector/ring metadata, reset enums, debug command enums, and firmware-visible media/module/FEC enums are all encoded here. `enum hnae3_module_type` is explicitly required to stay consistent with firmware.
- Dependencies/integration: heavily tied to Linux netdev/ethtool/DCB/Pci APIs and used by both common-library code (`hclge_comm_*`) and NIC-specific code (`hns3_*`). The public registration functions (`hnae3_register_ae_dev`, `hnae3_register_client`, etc.) make this header the subsystem contract surface.
- Risks/study notes: large vtables mean feature support is mostly optional and must be checked before calling; bit/enum ordering is hardware ABI sensitive; `hnae3_handle` uses a union where `netdev` aliases the first member of client-private layouts, so consumers must know which client type is active; helper macros such as `hnae3_set_bit`/`get_bit` and ring pointer helpers are small but widely relied upon.
