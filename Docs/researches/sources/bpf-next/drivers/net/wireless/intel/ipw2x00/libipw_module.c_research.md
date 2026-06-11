# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_module.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_module.c`
Purpose: module init/exit and allocator for `libipw_device` instances plus shared network list storage.
Important symbols/configuration: `alloc_libipw`, `free_libipw`, network allocation/init/aging helpers, module metadata, `libipw_init/exit`, optional `/proc/net/ieee80211/debug_level` under `CONFIG_LIBIPW_DEBUG`.
Dependencies: cfg80211 `wiphy_new/free`, netdev allocation, procfs, `libipw_crypto_*` init ordering, `libipw.h`.
Integration role: bootstraps the shared stack as a kernel module and registers built-in crypto backends; per-device allocation wires up `wireless_dev`, scan storage, defaults for fragmentation, WEP openness, and host crypto behavior.
Risks/study notes: cleanup ordering matters because crypto backends are global while `crypt_info` is per-device; monitor mode skips `wiphy`; `libipw_networks_allocate` preallocates 128 network records, so scan cache sizing is fixed; procfs debug interface is legacy and mutable at runtime.
