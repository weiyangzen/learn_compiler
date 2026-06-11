# Research: sources/bpf-next/drivers/nvme/host/multipath.c

Source group: `group-002933-7944fe48cebd`
Grouped report: `Docs/researches/groups/group-002933-7944fe48cebd_research.md`

## `sources/bpf-next/drivers/nvme/host/multipath.c`

Purpose: native NVMe multipath and ANA management for namespace-head devices, including path selection, requeue/failover behavior, sysfs policy knobs, and delayed removal.

Important symbols/configuration:
- Global policy/module params: `multipath`, `multipath_always_on`, `iopolicy` with values `NVME_IOPOLICY_NUMA`, `NVME_IOPOLICY_RR`, `NVME_IOPOLICY_QD`.
- Request helpers: `nvme_failover_req`, `nvme_mpath_start_request`, `nvme_mpath_end_request`.
- Path selection: `nvme_find_path` dispatches to `nvme_numa_path`, `nvme_round_robin_path`, or `nvme_queue_depth_path`.
- ANA handling: `nvme_read_ana_log`, `nvme_parse_ana_log`, `nvme_update_ana_state`, `nvme_anatt_timeout`.
- Namespace-head lifecycle: `nvme_mpath_alloc_disk`, `nvme_mpath_set_live`, `nvme_mpath_remove_disk`, `nvme_remove_head_work`, requeue and partition-scan work items.
- Sysfs attributes: subsystem `iopolicy`; per-path `ana_grpid`, `ana_state`, `queue_depth`, `numa_nodes`; per-head `delayed_removal_secs`.

Dependencies:
- `nvme.h` core data structures, especially `nvme_ns_head`, `nvme_ns`, `nvme_ctrl`, and multipath-related flags.
- Block layer bio requeue/freeze APIs.
- SRCU and subsystem locking for concurrent path lookup and namespace list mutation.

Integration role:
- Creates the shared multipath disk and cdev for eligible namespaces.
- Redirects bios submitted to the namespace-head device onto a selected live path, or requeues/fails them if no usable path exists.
- Maintains ANA state and current-path caches per NUMA node, and exposes policy/runtime state to sysfs.

Risks:
- Heavy SRCU + workqueue + delayed-removal concurrency; current-path caches, `head->list`, and disk lifetime must remain synchronized.
- ANA parsing trusts controller-reported group counts and sizes but does guard with bounds checks and warnings; malformed logs can still force controller reset or ANA disablement.
- Requeue behavior depends on `delayed_removal_secs` / `NVME_NSHEAD_QUEUE_IF_NO_PATH`; misconfiguration can trade fast failure for indefinite-looking retries during outages.
- Round-robin intentionally skips the current path once; understanding fallback behavior matters when debugging path stickiness.

Study notes:
- `nvme_available_path` distinguishes “usable now” from “might recover soon”; that distinction drives fail vs requeue.
- `nvme_mpath_add_sysfs_link` is careful to avoid duplicate links by using `NVME_NS_SYSFS_ATTR_LINK`.
