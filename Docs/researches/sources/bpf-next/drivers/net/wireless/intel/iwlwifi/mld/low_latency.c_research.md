# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/low_latency.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/low_latency.c`
Implements automatic low-latency mode detection from VO/VI traffic counters. Packet-path updates call `iwl_mld_low_latency_update_counters()`, a delayed worker aggregates per-queue/per-MAC counters over a 10-second window, toggles `LOW_LATENCY_TRAFFIC` via `iwl_mld_vif_update_low_latency()`, and sends `LOW_LATENCY_CMD`; P2P clients additionally trigger power/EMLSR adjustments. Risks are concurrency and policy edges: counters are per-RXQ with spinlocks, scheduling depends on jiffies windows, and the VO/VI classifier currently treats AC selection conservatively through a TID-to-AC map.
