# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/wsm.c

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/wsm.c`
Purpose: implementation of the CW1200 WSM host interface: command serialization, confirmations/indications, TX port locking, RX dispatch, and WSM buffer management.

Important symbols/configuration: `WSM_GET/PUT` macros implement packed little-endian protocol parsing/serialization with underflow/nomem exits; `wsm_cmd_send()` serializes a command through `priv->wsm_cmd`, wakes BH, waits with timeout, and kills BH on stuck firmware; request helpers (`wsm_configuration`, `wsm_join`, `wsm_scan`, `wsm_write_mib`, etc.) marshal specific WSM commands; `wsm_handle_rx()` demultiplexes confirms vs indications and invokes callbacks such as `cw1200_tx_confirm_cb()` and `cw1200_rx_cb()`; `wsm_get_tx()` arbitrates between pending commands and queued data frames.

Dependencies: CW1200 core state, BH thread/wakeups, queue implementation, mac80211 frame inspection, workqueue callbacks, and definitions from `wsm.h`.

Integration role: this is the firmware protocol engine. Higher layers call typed helpers; lower BH/RX paths call `wsm_handle_rx()` and `wsm_get_tx()` to move bytes to and from firmware.

Risks: protocol parsing is fragile and firmware-trust-sensitive; timeout handling is intentionally aggressive and can terminate BH on stuck firmware; command completion is synchronized via shared state and waitqueues, so races matter; many request IDs are literal numeric constants; TX arbitration mixes command priority, queue state, power-save masks, and firmware quirks in one path.

Study notes: start with `wsm_cmd_send()` and `wsm_handle_rx()` to understand request/response lifecycle, then inspect `wsm_get_tx()` plus `wsm_handle_tx_data()` to see how queued 802.11 frames are turned into firmware submissions.
