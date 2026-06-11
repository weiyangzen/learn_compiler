# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/main.c

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/main.c`
- Purpose: main mac80211-facing implementation for `libertas_tf`: device bring-up/teardown, workqueue-driven command and TX handling, RX path adaptation, and module init/exit.
- Important symbols/config: firmware version gate `LBTF_FW_VER_MIN/MAX`, module parameter `libertas_tf_debug`, static 2.4 GHz channel/rate tables, workqueue `lbtf_wq`, and mac80211 ops table `lbtf_ops`.
- Command flow: `lbtf_cmd_work()` processes pending firmware responses and retry-on-timeout logic; `command_timer_fn()` marks timeouts and requeues work. TX flow is asynchronous through `lbtf_op_tx()` and `lbtf_tx_work()`.
- Integration role: `lbtf_add_card()` allocates/registers `ieee80211_hw`, copies channel/rate capabilities into the wiphy, programs firmware, fetches HW spec, and registers with mac80211. `lbtf_rx()` translates firmware `rxpd` metadata into `ieee80211_rx_status`.
- Dependencies: heavy mac80211/cfg80211 integration, transport callbacks from `struct lbtf_ops`, and command helpers declared in the header.
- Risks: `lbtf_tx_work()` dereferences `priv->vif->type` before checking `priv->vif` is non-NULL, so queueing TX before interface setup would be unsafe. `lbtf_op_add_interface()` accepts AP/MESH, but `lbtf_add_card()` advertises only `STATION | ADHOC` in `interface_modes`; that visible mismatch is worth tracing. Retry logic requeues timed-out commands to the head of the pending list, which can starve later commands under repeated failures.
- Study notes: the RX padding fixup is subtle and tied to QoS/A4/A-MSDU framing rules; the TX path relies on the firmware-specific `txpd` prepended in skb headroom.
