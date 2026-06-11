# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mld.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mld.c`
Top-level opmode entry/exit and transport/runtime integration. It registers the `iwlmld` opmode, constructs `struct iwl_mld`, initializes FW runtime callbacks, defines command-name tables per firmware group, configures transport parameters, performs the early FW boot used to read NVM before stopping FW again, then wires LED/scan/low-latency/HW registration/debugfs/PTP/thermal; the stop path tears all of that down. It also handles transport callbacks such as queue-full, RF-kill, NIC error, SW reset/restart initiation, dump triggers, and D3-powered-off cleanup; major risks are startup ordering, retry/error unwinding correctness, and the many global tables/constants that must stay aligned with firmware ABI.
