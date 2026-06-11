## `sources/bpf-next/drivers/net/ethernet/broadcom/cnic_defs.h`
Purpose: hardware/firmware ABI header for CNIC offload paths. It defines wire-format work/completion queue entries, ramrod opcodes, and large connection-context layouts for L4 TCP offload, FCoE, iSCSI, and L5CM.

Important symbols/configuration:
- Opcode/command constants such as `L4_KWQE_OPCODE_VALUE_*`, `L4_KCQE_OPCODE_VALUE_*`, `L5CM_RAMROD_CMD_ID_*`, `FCOE_RAMROD_CMD_ID_*`.
- Generic queue entry structs: `struct l4_kcq`, `struct l4_kwq_*`, `struct fcoe_kcqe`, `union fcoe_kwqe`.
- Per-storm context structs: `cstorm_*`, `tstorm_*`, `ustorm_*`, `xstorm_*`, plus top-level `struct fcoe_context` and `struct iscsi_context`.
- Endianness-sensitive layout is pervasive via `#if defined(__BIG_ENDIAN)` / `__LITTLE_ENDIAN)`, and many blocks are explicitly marked `$$KEEP_ENDIANNESS$$`.
- Field encoding is done with masks/shifts macros rather than C bitfields, which is typical for firmware-defined packed layouts.

Dependencies visible in the file:
- Relies on kernel integer/endian types like `u8/u16/u32`, `__le16/__le32`.
- Uses externally defined types/macros not declared here, including `struct regpair`, `struct timers_block_context`, `struct spe_hdr`, and `FCOE_KCQE_OPCODE_*`.
- Assumes surrounding code will populate/consume these structs exactly as firmware expects.

Integration role:
- This is the schema layer between the CNIC driver and on-NIC firmware/microcode.
- The L4 sections model TCP offload requests/completions (`connect`, `close`, `reset`, `offload_pg`, `upload`).
- The FCoE sections define init/offload/enable/destroy/stat ramrods, task context entries, SQ/XFRQ elements, and storm contexts.
- The iSCSI/L5CM sections define connection/task contexts and passive/active connection buffers for the storage/TCP offload stack.

Risks:
- Extremely ABI-fragile: field order, width, and endianness must remain exact.
- Heavy use of reserved fields means silent firmware incompatibility is possible if callers write unexpected values.
- No visible compile-time size/assert checks in this header.
- Repeated near-duplicate context patterns across protocols/storms increase maintenance error risk.

Study notes:
- Read this as a layout catalog, not algorithmic code.
- Start from top-level flow objects: `l4_kwq_*`/`l4_kcq`, `union fcoe_kwqe`/`struct fcoe_kcqe`, `struct fcoe_context`, `struct iscsi_context`, `struct l5cm_*`.
- Track masks/shifts alongside the owning field; they are the real semantic documentation.
- Treat every `$$KEEP_ENDIANNESS$$` block as firmware-facing binary contract.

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

## `sources/bpf-next/drivers/net/ethernet/broadcom/genet/Makefile`
Purpose: Kbuild fragment for the Broadcom GENET Ethernet driver.

Important symbols/configuration:
- `obj-$(CONFIG_BCMGENET) += genet.o`
- `genet-objs := bcmgenet.o bcmmii.o bcmgenet_wol.o`

Dependencies/integration role:
- The driver is built only when `CONFIG_BCMGENET` is enabled.
- The final `genet.o` is a composite object assembled from three component objects listed in `genet-objs`.
- This file is the build-system entry point connecting the GENET driver sources into the kernel.

Risks:
- Build composition is entirely declarative here; any file rename/removal must be reflected in `genet-objs`.
- Missing or mismatched Kconfig symbol wiring would exclude the driver from builds.

Study notes:
- Use this file as the module composition map: start analysis from the three listed objects in this order when studying the GENET driver subset.
