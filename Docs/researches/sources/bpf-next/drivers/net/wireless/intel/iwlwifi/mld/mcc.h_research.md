# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mcc.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mcc.h`
Small MCC/regulatory interface header. It exposes startup MCC init, async MCC-update handling, “refresh changed regdomain”, and direct regdomain fetch APIs; callers elsewhere use this to fold firmware locality state into the larger startup and notification flows. Study note: the header boundary makes MCC logic fairly self-contained.
