# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.h

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.h`
- Purpose: public definitions for the notification-wait subsystem.
- Important symbols/configuration: `struct iwl_notif_wait_data`, `struct iwl_notification_wait`, `MAX_NOTIF_CMDS`, and inline helpers `iwl_notification_notify()` / `iwl_notification_wait_notify()`.
- Dependencies/integration: abstracts notification waiting for higher-level firmware flows such as PNVM initialization and any host-command completion paths that use async notifications.
- Risks: the lock annotations (`__acquires`, `__releases`) describe intended lifetime discipline, but actual correctness still depends on callers not reusing entries after removal.
- Study notes: read together with `notif-wait.c`; the header documents the one-shot design and stack-allocation expectation clearly.
