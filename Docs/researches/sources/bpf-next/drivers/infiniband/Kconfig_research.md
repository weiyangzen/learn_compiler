# Research: sources/bpf-next/drivers/infiniband/Kconfig

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/infiniband/Kconfig`
- **Purpose:** Top-level Kconfig menu for the InfiniBand/RDMA subsystem and its major feature families.
- **Key symbols/config:** `INFINIBAND`, `INFINIBAND_USER_MAD`, `INFINIBAND_USER_ACCESS`, `INFINIBAND_USER_MEM`, `INFINIBAND_ON_DEMAND_PAGING`, `INFINIBAND_ADDR_TRANS`, `INFINIBAND_ADDR_TRANS_CONFIGFS`, plus `source` inclusions for HW/SW/ULP drivers.
- **Dependencies:** Core networking, MMU for userspace verbs, optional configfs/HMM/MMU notifier pieces for advanced features.
- **Integration role:** Defines the subsystem feature matrix and conditionally includes all provider/upper-layer driver Kconfigs.
- **Risks / study notes:** The `if INFINIBAND_USER_ACCESS || !INFINIBAND_USER_ACCESS` block is effectively always true once `INFINIBAND` is enabled, so it serves more as structure than gating. Userspace support is split between MAD and verbs/CM, which matters when minimizing ABI surface.
