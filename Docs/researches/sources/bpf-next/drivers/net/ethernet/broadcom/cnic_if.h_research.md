# Research: sources/bpf-next/drivers/net/ethernet/broadcom/cnic_if.h

Source group: `group-002417-e47b337d3a2f`
Grouped report: `Docs/researches/groups/group-002417-e47b337d3a2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/cnic_if.h`
Purpose: public interface header between the CNIC core, lower NIC driver, and upper-layer protocol consumers (RDMA, iSCSI, FCoE, L4/TCP offload).

Important symbols/configuration:
- Versioning and ULP IDs: `CNIC_MODULE_VERSION`, `CNIC_ULP_RDMA`, `CNIC_ULP_ISCSI`, `CNIC_ULP_FCOE`, `CNIC_ULP_L4`.
- Queue descriptor formats: `struct kwqe`, `struct kwqe_16`, `struct kcqe`, with layer/opcode extraction macros.
- Control-plane command IDs: `CNIC_CTL_*`, `DRV_CTL_*`, plus `struct cnic_ctl_info` and `struct drv_ctl_info`.
- Core callback tables:
  - `struct cnic_ops`: callbacks exposed by CNIC to NIC drivers.
  - `struct cnic_ulp_ops`: callbacks exposed by ULPs to CNIC.
- Main shared objects:
  - `struct cnic_eth_dev`: NIC-facing registration/capability surface.
  - `struct cnic_dev`: CNIC-facing device abstraction exported to ULPs.
  - `struct cnic_sock`: CNIC-managed offload socket state for connection manager operations.
- Ring/page sizing is normalized with `CNIC_PAGE_BITS`, capped at 16K.

Dependencies visible in the file:
- Includes `bnx2x/bnx2x_mfw_req.h`, notably for `union drv_info_to_mcp` and `struct fcoe_capabilities`.
- Uses kernel types and objects such as `struct module`, `struct pci_dev`, `struct net_device`, `atomic_t`, `dma_addr_t`, `struct sockaddr_in`, `struct sockaddr_in6`, `ETH_ALEN`.
- MMIO access helpers (`CNIC_WR`, `CNIC_RD`, etc.) assume `regview` is valid mapped device memory.

Integration role:
- Defines the handshake between three layers:
  - NIC driver registers CNIC support through `drv_register_cnic` and queue/control callbacks in `struct cnic_eth_dev`.
  - CNIC exposes device/CM services through `struct cnic_dev`.
  - ULPs register via `cnic_register_driver()` and receive KCQEs, net events, and CM completions through `struct cnic_ulp_ops`.
- `struct cnic_sock` bridges generic connection-manager requests to firmware queue entries stored in `kwqe1/2/3`.

Risks:
- This is a shared contract header; field or callback changes have broad blast radius.
- Concurrency matters: comments mention RCU protection, and `cnic_sock` / `cnic_dev` use flags plus `atomic_t` refs.
- Fixed capacities such as `MAX_CNIC_VEC`, `MAX_CNIC_CTL_DATA`, and `MAX_NPIV_ENTRIES` can become hidden limits.
- The queue-entry encoding macros must stay consistent with firmware-facing definitions elsewhere, especially `cnic_defs.h`.

Study notes:
- Follow registration flow first: `cnic_register_driver()` -> `struct cnic_ulp_ops` -> `struct cnic_dev`.
- Then trace NIC integration via `struct cnic_eth_dev` and its `drv_submit_kwqes_*` / `drv_ctl` hooks.
- Compare generic `kwqe`/`kcqe` fields here with protocol-specific layouts in `cnic_defs.h`.
