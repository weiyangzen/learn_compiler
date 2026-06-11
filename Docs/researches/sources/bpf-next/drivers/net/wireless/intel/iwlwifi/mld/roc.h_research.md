# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/roc.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/roc.h`
- Purpose: declaration header for ROC start/cancel entry points and ROC firmware notification handling.
- Integration role: used by mac80211 op callbacks and notification dispatch.
- Study notes: small header, but ROC is tied into notification-object cancellation through `notif.c`, not exposed here.
