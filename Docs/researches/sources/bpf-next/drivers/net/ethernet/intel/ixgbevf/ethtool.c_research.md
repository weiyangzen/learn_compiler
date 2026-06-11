# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ethtool.c

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ethtool.c`
- Purpose: ethtool implementation for the VF driver: link settings, register dumps, ring sizing, coalescing, stats strings/data, RSS retrieval, diagnostics, and private flags.
- Important symbols/configuration: stats metadata is centralized in `struct ixgbe_stats` and `ixgbevf_gstrings_stats`; `ixgbevf_get_link_ksettings` reports only the current speed with autoneg disabled; `ixgbevf_get_regs` exposes 45 VF registers; `ixgbevf_set_ringparam` reallocates queue resources, including XDP rings, under `__IXGBEVF_RESETTING`; `ixgbevf_diag_test` supports offline link/register self-tests; `ixgbevf_get/set_coalesce` map ethtool usecs to EITR register format; RSS access uses mailbox-backed getters on older hardware and local cached tables on X550 VF and newer; private flag support currently exposes only `legacy-rx`.
- Dependencies: depends on `ixgbevf.h` for adapter/ring structure and resource management entry points, kernel ethtool API, and mailbox helpers for RSS on older devices.
- Integration role: user-space control/inspection surface for the VF netdevice. Several handlers trigger full VF down/up or reset paths, so this file is operationally tied to resource lifecycle and mailbox synchronization.
- Risks: `set_ringparam` has a large realloc/swap path with multiple failure exits; stats string count depends on live queue counts and must match the data-population loops; register tests perform real MMIO writes and are only safe in the driver’s expected offline mode; RSS behavior differs by MAC generation.
- Study notes: the most important flow is `set_ringparam`, because it shows how queue resources are cloned, replaced, and recovered. For observability, pair `get_strings` with `get_ethtool_stats`.
