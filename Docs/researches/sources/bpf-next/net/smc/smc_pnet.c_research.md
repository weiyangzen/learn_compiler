# Research: sources/bpf-next/net/smc/smc_pnet.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_pnet.c`
- Purpose: implements SMC PNET management and lookup. It exposes a generic-netlink family (`smc_pnet_nl_family`) for `GET/ADD/DEL/FLUSH`, stores per-netns table entries in `struct smc_pnetentry`, and tracks live netdevice references plus user-assigned PNETIDs for IB and SMC-D devices.
- Important symbols/dependencies: `smc_pnet_policy`, `smc_pnet_enter()`, `smc_pnet_add_eth()`, `smc_pnet_add_ib()`, `smc_pnet_remove_by_pnetid()`, the netdevice notifier, and lookup helpers such as `smc_pnet_find_roce_resource()` / `smc_pnet_find_ism_resource()`. It depends on per-net SMC state (`smc_net_id`), RDMA/IB device lists, SMC-D device lists, and hardware PNETID lookup via `smc_pnetid_by_dev_port()`.
- Integration/risk/study notes: init-net is special: IB/SMC-D user mappings are only applied in `init_net`, while non-init namespaces only manage ETH mappings. Base-device resolution (`__pnet_find_base_ndev`) walks only one lower-device path and uses the first device in stacked/bonded setups. Matching treats NUL and `_S` as terminators, so trailing sentinel semantics matter when comparing hardware vs table PNETIDs.
