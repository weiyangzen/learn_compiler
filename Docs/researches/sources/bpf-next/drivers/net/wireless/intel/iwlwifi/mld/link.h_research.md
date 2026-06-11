# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/link.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/link.h`
Defines the per-link state container shared across interface, STA, key, and link-management code. `struct iwl_mld_link` stores restart-cleared FW identity/activation/QoS/channel/key state plus persistent internal STAs, key staging slots, beacon energy, silent-deactivation flag, and cached probe-response data; `iwl_mld_cleanup_link()` shows the expected restart teardown ordering. Study notes: `NORMALIZE_PERCENT_TO_255()` is part of the link-grade math contract, and the header makes clear that active link state is RCU-visible and restart-aware.
