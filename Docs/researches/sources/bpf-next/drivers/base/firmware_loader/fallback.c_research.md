# Research: sources/bpf-next/drivers/base/firmware_loader/fallback.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/fallback.c`
- Purpose: implements userspace sysfs fallback for firmware loading after direct lookup fails.
- Important symbols: `firmware_fallback_sysfs()`, `fw_load_from_user_helper()`, `kill_pending_fw_fallback_reqs()`, `fw_fallback_set_cache_timeout()`, and internal `pending_fw_head`.
- Policy logic: `fw_run_sysfs_fallback()` checks global config, per-request flags, and LSM approval; `fw_force_sysfs_fallback()` decides whether fallback is mandatory.
- Dependencies: sysfs instance creation (`fw_create_instance()`), state machine in `fw_priv`, usermode helper locking, security hooks, and class device add/remove.
- Integration role: called from `firmware_loader/main.c` only after direct filesystem and optional platform fallback fail.
- Risks / study notes: fallback can wait forever when using the custom non-uevent path; abort handling updates shared fw state under `fw_lock`; pending requests can be force-killed during suspend/shutdown.
