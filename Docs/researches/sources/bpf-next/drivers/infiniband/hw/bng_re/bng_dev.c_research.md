# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_dev.c

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_dev.c`
Purpose: module entry, auxiliary-bus probe/remove, device object allocation, netdev registration, chip-context setup, firmware-channel bring-up/teardown, stats-context provisioning, and debugfs wiring for the Broadcom RoCE device.

Important symbols/configuration: `bng_re_dev_add`; `bng_re_setup_chip_ctx`/`bng_re_destroy_chip_ctx`; HWRM helpers `bng_re_init_hwrm_hdr`, `bng_re_fill_fw_msg`, `bng_re_net_ring_alloc/free`, `bng_re_stats_ctx_alloc/free`, `bng_re_query_hwrm_version`; lifecycle cores `bng_re_dev_init` and `bng_re_dev_uninit`; auxiliary driver hooks `bng_re_probe`, `bng_re_remove`, `bng_re_mod_init`, `bng_re_mod_exit`; flags `BNG_RE_FLAG_NETDEV_REGISTERED` and `BNG_RE_FLAG_RCFW_CHANNEL_EN`.

Dependencies: RDMA core `ib_alloc_device`/`ib_dealloc_device`; auxiliary bus; Broadcom Ethernet auxiliary structures and messaging (`bnge_auxr_dev`, `bnge_register_dev`, `bnge_send_msg`, HWRM structs/opcodes); debugfs helpers; firmware channel helpers from `bng_fw.*`; resource allocators from `bng_res.*`.

Integration role: this is the top-level driver orchestrator. It binds to an auxiliary device named `bng_en.rdma`, acquires MSI-X/topology info from the Ethernet side, allocates CREQ/NQ and stats resources, boots the RoCE firmware channel, and stores the resulting state in `struct bng_re_dev`.

Risks: unwind paths are long and stateful, so flag ordering matters; some cleanup calls assume partial init state is coherent; `bng_re_remove_device()` ignores its `aux_dev` argument; error logging sometimes uses objects after failure-prone setup; `bng_re_unregister_debugfs()` uses non-recursive remove while per-device cleanup uses recursive removal.

Study notes: start with `bng_re_dev_init()` as the canonical bring-up sequence; it reveals the dependency chain: register with BNGE, verify MSI-X, setup chip context, query HWRM version, allocate/enable RCFW channel, allocate stats context, initialize firmware. Cross-reference `bng_re_dev_uninit()` to confirm intended reverse teardown.
