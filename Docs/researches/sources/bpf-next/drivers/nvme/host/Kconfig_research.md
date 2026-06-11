# Research: sources/bpf-next/drivers/nvme/host/Kconfig

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/host/Kconfig`
- Purpose: host-side NVMe feature matrix.
- Important symbols/config: core options `NVME_CORE`, `BLK_DEV_NVME`, `NVME_MULTIPATH`, `NVME_VERBOSE_ERRORS`, `NVME_HWMON`, fabrics transports (`NVME_RDMA`, `NVME_FC`, `NVME_TCP`, `NVME_TCP_TLS`), host auth (`NVME_HOST_AUTH`), and Apple platform driver (`NVME_APPLE`).
- Dependencies/integration: controls compilation of host transport/core code and pulls in common auth/keyring pieces where needed, e.g. `NVME_HOST_AUTH` selects `NVME_AUTH` and `NVME_KEYRING`.
- Risks/study notes: TLS support is layered under `NVME_TCP`; Fabrics and host auth are decoupled options, so authentication code exists even beyond pure TCP TLS.
