# Research: sources/bpf-next/drivers/vdpa/ifcvf/ifcvf_base.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/ifcvf/ifcvf_base.c`
Low-level IFCVF hardware access over modern virtio PCI capabilities: scans vendor caps in `ifcvf_init_hw()`, maps common/notify/ISR/device config, exposes queue/config vector programming, feature/status getters/setters, and live-migration queue state access through `lm_cfg`. Dependencies are modern virtio PCI register layouts, BAR mappings populated elsewhere, and `struct ifcvf_hw` from the header. Risks worth studying are the capability parsing assumptions, support limited to net/block config sizing, the unusual pointer arithmetic on `vq_state_region`, and `ifcvf_get_driver_features()` selecting via `device_feature_select` while reading `guest_feature`.
