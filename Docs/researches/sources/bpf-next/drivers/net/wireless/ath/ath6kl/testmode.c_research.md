# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/testmode.c

Source group: `group-002751-e7a5cd6f70e8`
Grouped report: `Docs/researches/groups/group-002751-e7a5cd6f70e8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/testmode.c`
- Purpose: nl80211 testmode command/event bridge for manufacturing/test firmware interaction.
- Important symbols/config: netlink attrs are `ATH6KL_TM_ATTR_CMD` and `ATH6KL_TM_ATTR_DATA`; supported command IDs are effectively only `ATH6KL_TM_CMD_TCMD`. `ATH6KL_TM_DATA_MAX_LEN` caps payload size at 5000 bytes.
- Dependencies: uses cfg80211 testmode skb helpers and sends raw payloads to firmware via `ath6kl_wmi_test_cmd()`. Incoming testmode responses are repackaged into cfg80211 events by `ath6kl_tm_rx_event()`.
- Integration role: provides a narrow userspace escape hatch for test firmware modes; the rest of the driver treats it as an auxiliary control path.
- Risks: payload contents are opaque to the driver; validation is limited to netlink attribute type/length presence. Unsupported commands return `-EOPNOTSUPP`.
- Study notes: this file is small by design. Pair it with `init.c` testmode firmware/testscript selection to see the full manufacturing-mode path.
