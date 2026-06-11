# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.h

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.h`
- Purpose: public interface for time-sync support and inline frame-enqueue helper.
- Important symbols/configuration: declarations for init/config/RX handlers; inline `iwl_mvm_time_sync_frame()` enqueues timing-measurement or FTM skbs when the peer matches `mvm->time_sync.peer_addr`.
- Dependencies: `mvm.h`, `linux/ieee80211.h`, and the `frame_list` queue managed in the `.c` file.
- Integration role: likely used on TX/RX paths to mark candidate frames that later firmware timestamp notifications will complete.
- Risks: the inline helper queues raw skb pointers with no deduplication or size bound visible here.
- Study notes: the header makes the feature model clear: configuration selects one peer, and matching frames are siphoned into a side queue for later timestamp completion.
