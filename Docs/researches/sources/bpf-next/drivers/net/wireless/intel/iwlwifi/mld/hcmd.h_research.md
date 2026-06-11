# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/hcmd.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/hcmd.h`
Tiny command wrapper layer that centralizes host-command submission policy for MLD code. `iwl_mld_send_cmd()` enforces “no sync commands outside wiphy lock”, blocks commands in D3 under `CONFIG_PM_SLEEP`, and always adds `CMD_SEND_IN_RFKILL`; the variadic PDU helpers build `iwl_host_cmd` structs for most call sites. Study note: many modules assume these wrappers provide the locking and RF-kill semantics, so changing them affects nearly every firmware command path.
