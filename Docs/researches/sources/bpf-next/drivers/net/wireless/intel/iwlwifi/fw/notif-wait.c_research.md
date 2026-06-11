# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.c`
- Purpose: generic wait-for-firmware-notification mechanism.
- Important symbols/configuration: `iwl_notification_wait_init()`, `iwl_init_notification_wait()`, `iwl_notification_wait()`, `iwl_wait_notification()`, and `iwl_abort_notification_waits()`.
- Dependencies/integration: uses a spinlocked list of wait entries, a waitqueue, and `struct iwl_rx_packet`; PNVM loading in this subset uses it to block until `PNVM_INIT_COMPLETE_NTFY`.
- Risks: matching supports both WIDE_ID and legacy default-group IDs, which is convenient but easy to misunderstand; wait entries are one-shot and commonly stack-allocated, so callers must follow the init/wait/remove lifetime pattern exactly.
- Study notes: the callback predicate (`fn`) is the extensibility point; notification arrival sets `triggered`, but waking sleepers is separate (`iwl_notification_notify()` inline in the header).
