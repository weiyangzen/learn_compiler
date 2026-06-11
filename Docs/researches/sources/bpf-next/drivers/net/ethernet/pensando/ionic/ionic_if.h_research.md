# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_if.h

Source group: `group-002611-8c6b32fd7e3e`
Grouped report: `Docs/researches/groups/group-002611-8c6b32fd7e3e_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_if.h`
- Purpose: firmware/driver interface contract for the Pensando Ionic NIC. This header defines the command opcodes, completion/status codes, MMIO register layouts, admin/device command unions, queue descriptors, notify events, port/LIF/device identity blocks, stats layouts, QoS/CMB/RDMA/VF control payloads, and BAR/register offsets.
- Important symbols/configuration: `enum ionic_cmd_opcode`, `enum ionic_status_code`, `struct ionic_admin_cmd` / `ionic_admin_comp`, identity unions (`ionic_dev_identity`, `ionic_lif_identity`, `ionic_port_identity`, `ionic_q_identity`), queue init/control payloads, descriptor encodings (`ionic_txq_desc`, `ionic_rxq_desc`), CMB discovery types, hardware timestamp fields, and register overlays (`ionic_dev_info_regs`, `ionic_dev_cmd_regs`, `ionic_dev_regs`). The inline helpers `color_match`, `encode_txq_desc_cmd`, and `decode_txq_desc_cmd` are small but ABI-critical.
- Dependencies/integration role: consumed by both MMIO device-command paths and AdminQ paths. Every runtime operation in the driver depends on these exact packed layouts, little-endian field types (`__le*`), ring sizes, and feature bits matching firmware expectations.
- Risks: ABI drift is the main hazard. Struct packing, union overlay size, descriptor bitfields, version fields (`IONIC_IDENTITY_VERSION_1`, `IONIC_DEV_IDENTITY_VERSION_2`), and BAR offsets must remain stable. Several fields are version-gated or capability-gated, so older/newer firmware mismatches can silently change behavior. Timestamp/CMB/RDMA/QoS/VF support is feature-bit driven and easy to misuse if caller code assumes presence.
- Study notes: read this as the canonical hardware ABI. Track command family boundaries first (device, port, LIF, queue, VF, FW, RDMA, QoS), then map which runtime code populates which command structs. The union-based “identity/info/config” blocks are large shared-memory snapshots rather than normal in-kernel structs.
