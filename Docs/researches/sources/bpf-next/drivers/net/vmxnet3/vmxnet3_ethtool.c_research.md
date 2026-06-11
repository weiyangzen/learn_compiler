# Research: sources/bpf-next/drivers/net/vmxnet3/vmxnet3_ethtool.c

Source group: `group-002715-9a12cace6b2e`
Grouped report: `Docs/researches/groups/group-002715-9a12cace6b2e_research.md`

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_ethtool.c`
- Purpose: ethtool-facing control and observability layer for vmxnet3. It exposes stats, register dumps, WOL, link settings, ring sizing, RSS controls, interrupt coalescing, channels, and feature toggles.
- Important symbols/config: stat descriptor tables (`vmxnet3_tq_dev_stats`, `vmxnet3_rq_driver_stats`, etc.), `vmxnet3_get_stats64`, `vmxnet3_fix_features`, `vmxnet3_features_check`, `vmxnet3_set_features`, `vmxnet3_set_ringparam`, `vmxnet3_set_rss_hash_opt`, `vmxnet3_set_coalesce`, and `vmxnet3_ethtool_ops`.
- Dependencies/integration: updates the same shared driver area programmed by `vmxnet3_drv.c`, sends device commands via `VMXNET3_REG_CMD`, and uses capability helpers like `vmxnet3_check_ptcapability`. Tunnel filtering depends on `vxlan.h`/`geneve.h` port constants and XDP status via `vmxnet3_xdp_enabled`.
- Risks: feature toggles are not just software flags; they mutate device capability registers and shared ABI fields. Ring changes and some RSS/coalesce operations force full quiesce/reset/recreate cycles, so failure handling must leave the device consistent. Register-dump layout is versioned and explicitly coupled to userspace expectations.
- Study notes: this file is the policy/control companion to the fast path. Compare `vmxnet3_declare_features` in `vmxnet3_drv.c` with `vmxnet3_set_features` here to see default-vs-runtime feature negotiation.
