# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.h`
Defines the tiny state container `struct ftm_initiator_data` and declares the FTM start/notification/cleanup APIs. The stored fields show the lifetime model clearly: one active cfg80211 request, its requesting `wireless_dev`, and per-peer response counters used as burst indexes.

Integration-wise this is the public seam between generic MLD code and the FTM implementation. Low risk, but the single-request design is a notable architectural constraint.
