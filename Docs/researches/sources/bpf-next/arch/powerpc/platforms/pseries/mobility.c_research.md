# Research: sources/bpf-next/arch/powerpc/platforms/pseries/mobility.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/mobility.c`
- Purpose: handles partition migration/mobility, including suspend/join orchestration, post-migration device-tree refresh, and sysfs control.
- Important symbols/config: `post_mobility_fixup()`, `pseries_migrate_partition()`, `pseries_suspend()`, `do_join()`, `do_suspend()`, `pseries_devicetree_update()`, `update_dt_node()`, `delete_dt_node()`, `mobility_sysfs_init()`. `CONFIG_PPC_WATCHDOG` adds watchdog timeout scaling.
- Dependencies: RTAS update-nodes/update-properties and `ibm,suspend-me`, H_JOIN/H_VASI_* hcalls, stop_machine, OF/DLPAR helpers, cacheinfo rebuild, VAS/HVPIPE migration hooks, security mitigation re-init.
- Integration role: migration entrypoint for the RTAS syscall path and `/sys/kernel/mobility/migration`; refreshes platform state after resume on the target host.
- Risks: suspend path coordinates all CPUs with `stop_machine()` and H_JOIN retries; DT update code mutates live OF nodes/properties and deliberately ignores `ibm,platform-facilities` removal/add semantics; migration error handling depends on VASI state-machine behavior.
- Study notes: `pseries_suspend_info` uses a shared atomic counter plus `done` flag to ensure only one CPU wakes the rest; after migration, firmware is reactivated before rebuilding the device tree and cache hierarchy view.
