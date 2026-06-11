# Research: sources/bpf-next/drivers/block/drbd/drbd_nl.c

Source group: `group-001062-26d53c4e73bf`
Grouped report: `Docs/researches/groups/group-001062-26d53c4e73bf_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_nl.c`
- Purpose: DRBD’s generic-netlink control plane. This file validates admin requests, maps them into DRBD state-machine operations, manages reply/error encoding, emits status dumps, and multicasts change notifications/events.
- Important symbols/configuration:
  - `drbd_pre_doit` / `drbd_post_doit`: per-command setup/teardown around netlink handlers. They allocate `drbd_config_context`, validate context attrs, resolve `device`/`resource`/`connection`, hold `kref`s, and always send the prepared reply skb.
  - `drbd_genl_cmd_flags[]`: declares which commands require a minor/resource/connection and drives early validation in `drbd_adm_prepare`.
  - Reply helpers `drbd_adm_send_reply`, `drbd_msg_put_info`, `drbd_msg_sprintf_info` centralize netlink reply formatting.
  - Admin entrypoints cover most control operations: role changes, disk/net/resource options, attach/detach, connect/disconnect, resize, invalidate, status, timeout type, create/delete resource/minor.
  - Metadata/device-size logic is concentrated in `drbd_md_set_sector_offsets`, `drbd_determine_dev_size`, `drbd_new_dev_size`, `drbd_check_al_size`, `sanitize_disk_conf`, and queue tuning in `drbd_reconsider_queue_parameters`.
  - Notification/status paths include `drbd_adm_dump_*`, `drbd_bcast_event`, `notify_*`, and initial-state dump logic via remembered state snapshots.
- Dependencies/integration:
  - Pulls in DRBD core state, request, protocol, limits, and generated generic-netlink API headers; depends heavily on external helpers such as `_drbd_request_state*`, `drbd_md_*`, `drbd_bitmap_io`, `conn_request_state`, `drbd_send_*`, `drbd_find_resource`, and destroy callbacks.
  - Integrates with kernel generic netlink, block queue limits, crypto shash allocation, usermode helpers, kthreads, RCU, IDR iteration, and kobject uevents.
  - Acts as the bridge between userspace `drbdsetup`-style configuration and the internal DRBD state engine.
- Risks:
  - Concurrency is subtle: comments explicitly note reliance on global `genl_lock`; some handlers temporarily drop it (`drbd_adm_set_role`) and compensate with `kref`s and per-resource mutexes.
  - Many paths combine RCU, spinlocks, mutexes, wait queues, and state transitions; attach/resize/detach code is especially race-sensitive.
  - ABI/compatibility is spread across protocol-version checks and feature flags in connect/net-opts/resize paths; older-peer handling is easy to regress.
  - Several operations synchronously wait for IO, bitmap work, helper execution, or worker-thread shutdown; deadlock avoidance is documented but intricate.
  - Helper-script return codes (`fence-peer`, other khelpers) are treated as protocol inputs; broken helpers can leave IO frozen or force unexpected outdating behavior.
- Study notes:
  - Good follow-up clusters are: `drbd_config_context` parsing and generated netlink schemas; the DRBD state engine functions called here; metadata/bitmap persistence paths; notification consumers and wire-protocol negotiation.
