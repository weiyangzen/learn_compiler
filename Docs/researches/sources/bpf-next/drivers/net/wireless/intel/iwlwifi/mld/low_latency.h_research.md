# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/low_latency.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/low_latency.h`
Declares the low-latency subsystem data structures and cause bits. `struct iwl_mld_low_latency` owns the delayed work, timestamps, per-MAC result bits, stop flag, and the per-queue counter array; `enum iwl_mld_low_latency_cause` lets traffic/debugfs/vif-type reasons compose into one per-VIF flag set. Integration role is broad: `mld.h` embeds this state, packet TX/RX paths feed it, and power/EMLSR code consumes the resulting mode changes.
