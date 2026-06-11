# Research: sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa_hw.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa_hw.c`
Purpose: low-level Octeon endpoint hardware access layer for the Marvell vDPA driver. It handles MMIO mailbox exchanges, virtio PCI capability discovery, feature negotiation, queue programming, and config-space reads.

Important symbols/configuration: `octep_process_mbox()` is the core request/response path for `GET/SET_VQ_STATE`; `OCTEP_HW_TIMEOUT` drives all polling; `feature_sel_write_with_timeout()` and `octep_write_queue_select()` implement device-specific ack semantics on selector registers; `octep_hw_caps_read()` walks vendor/virtio PCI caps and populates `oct_hw`.

Dependencies/integration: depends on `octep_vdpa.h`, virtio PCI common config helpers (`vp_ioread16`, `vp_iowrite64_twopart`), PCI BAR mappings, and firmware-defined signatures/vendor data. `octep_vdpa_main.c` uses this file as its hardware backend.

Risks: mailbox buffer size must be 4-byte aligned; mailbox/capability parsing assumes firmware/MMIO layout correctness; queue-select/feature-select polling is device-specific and can stall startup; `octep_hw_caps_read()` trusts capability chain order/content after minimal validation; `octep_get_config_size()` only knows `NET` and `CRYPTO`.

Study notes: the file models a modern virtio device whose config space is firmware-emulated in BAR memory rather than standard PCI config reads, so capability reads are done via `octep_pci_caps_read()` instead of normal PCI helpers.
