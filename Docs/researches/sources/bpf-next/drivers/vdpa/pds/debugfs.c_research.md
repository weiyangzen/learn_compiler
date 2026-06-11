# Research: sources/bpf-next/drivers/vdpa/pds/debugfs.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/debugfs.c`
Purpose: debugfs instrumentation for Pensando vDPA management and live device state.

Important symbols/configuration: `pds_vdpa_debugfs_create/destroy()` manage the module root; `identity_show()`, `config_show()`, and `vq_show()` dump management info, virtio-net config/status/features, and per-queue runtime data; `print_feature_bits_all()` decodes many virtio feature bits to names.

Dependencies/integration: reads from `pds_vdpa_aux`, `pds_vdpa_device`, and `virtio_pci_modern_device`. `aux_drv.c` adds identity nodes at probe time; `vdpa_dev.c` adds/removes live device config/VQ nodes when a vDPA device is created/deleted.

Risks: debugfs output is read-only but exposes detailed queue addresses and MAC/config state; feature decoding is hand-maintained and incomplete for unknown bits; `PRINT_SBIT_NAME` strips the `VIRTIO_CONFIG_S_` prefix by pointer arithmetic, which is terse but brittle to naming changes.

Study notes: useful for tracing feature negotiation and queue programming without instrumenting the adminq path.
