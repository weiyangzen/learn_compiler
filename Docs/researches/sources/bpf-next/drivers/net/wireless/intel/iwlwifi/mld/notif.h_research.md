# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/notif.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/notif.h`
- Purpose: declares RX entry points, async worker, cancellation helpers, and the object-type enum used by notification ownership/cancellation.
- Important symbols: `enum iwl_mld_object_type` defines the cancellation namespace (`LINK`, `STA`, `VIF`, `ROC`, `SCAN`, `FTM_REQ`, `NAN`).
- Integration role: shared contract between notification producers/consumers and teardown paths such as ROC/NAN cleanup.
- Study notes: `iwl_mld_delete_handlers()` and `iwl_mld_cancel_notifications_of_object()` are distinct; one deletes by command ID, the other by object binding.
