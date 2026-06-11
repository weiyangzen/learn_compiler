# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.c

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.c`
- Purpose: device-wide and link-station debugfs implementation for diagnostics, fault injection, firmware stats, memory/register access, beacon/packet injection, TAS/RFI/LTR config, and other developer hooks.
- Important symbols: many `iwl_dbgfs_*` handlers; notable areas are firmware/temperature control, stats dumps, `mem` raw access, `inject_packet`/`inject_beacon_ie`, `he_sniffer_params`, and link-sta wrappers for `rs_data`/`amsdu_len`; `iwl_mvm_dbgfs_register()` wires entries into debugfs.
- Dependencies: extensive MVM core helpers, transport memory/PRPH access, firmware command/version checks, `debugfs.h` macros, and mac80211 objects for VIF/STA/link-specific files.
- Integration role: this is the operational/debug surface for the driver, often bypassing normal policy paths to inspect or mutate live firmware/driver state.
- Risks: many entries are powerful and potentially destabilizing (`mem`, PRPH, firmware restart/NMI, packet injection); correctness depends on firmware-running checks, locking, and exact payload formats. Some interfaces intentionally support unsupported or force modes for debugging.
- Study notes: separate “safe observability” files from “state mutation / fault injection” files; the wrapper macros and link-sta adapters near the bottom explain how debugfs handlers are parameterized.
