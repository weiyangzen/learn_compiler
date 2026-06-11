# Research: sources/bpf-next/drivers/nvme/target/Kconfig

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/target/Kconfig`
- Purpose: Kconfig menu for NVMe target-side support and transport/features selection.
- Important symbols/configuration:
  - Root option `NVME_TARGET` enables the target core and selects `CONFIGFS_FS`; TLS support additionally selects `NVME_KEYRING` and `KEYS`.
  - Transport toggles: `NVME_TARGET_LOOP`, `NVME_TARGET_RDMA`, `NVME_TARGET_FC`, `NVME_TARGET_FCLOOP`, `NVME_TARGET_TCP`, `NVME_TARGET_PCI_EPF`.
  - Feature toggles: `NVME_TARGET_DEBUGFS`, `NVME_TARGET_PASSTHRU`, `NVME_TARGET_TCP_TLS`, `NVME_TARGET_AUTH`.
  - Dependency gates are explicit, e.g. `NVME_TARGET_TCP_TLS` depends on `NVME_TARGET_TCP` and selects `NET_HANDSHAKE` and `TLS`.
- Dependencies:
  - BLOCK, INET, INFINIBAND, PCI_ENDPOINT, NVME_CORE, and optional TLS/auth infrastructure depending on feature.
- Integration role:
  - Controls which target objects the Makefile builds and which code paths are compiled via `#ifdef`/`IS_ENABLED`.
  - Exposes policy choices that affect runtime configfs behavior, TLS support, passthrough, and auth support.
- Risks / tricky areas:
  - Some features are tightly coupled: target TLS requires kernel handshake/TLS support; passthrough requires `NVME_CORE` in compatible linkage mode.
  - Help text references external tooling (`nvmetcli`, `ktls-utils`), but this file itself only defines compile-time gates.
- Study notes:
  - When analyzing target code, map `#ifdef CONFIG_NVME_TARGET_*` branches back to these symbols first.
