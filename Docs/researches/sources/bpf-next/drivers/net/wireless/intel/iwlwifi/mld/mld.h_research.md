# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mld.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mld.h`
Central shared header for the opmode. It documents architecture/locking/resource lifecycles, defines the master `struct iwl_mld` with restart-cleared and persistent regions, embeds major subsystems (scan, FW runtime, async notifications, low latency, thermal, time sync, FTM, PTP), and provides many inline helpers for antenna selection, band translation, FW-ID allocation, cleanup, RF-kill state, and command/notification support types. This file is the core integration map for the subset; study it first to understand restart semantics, object mapping arrays, and why so much code assumes `wiphy->mtx` plus RCU rather than private mutexes.
