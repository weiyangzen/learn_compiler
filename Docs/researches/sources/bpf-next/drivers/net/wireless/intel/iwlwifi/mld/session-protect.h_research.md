# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/session-protect.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/session-protect.h`
- Purpose: header for session-protection APIs plus lightweight state object.
- Important symbols: `struct iwl_mld_session_protect` (`end_jiffies`, `duration`, `session_requested`) and default timing constants `IWL_MLD_SESSION_PROTECTION_ASSOC_TIME_MS` / `...MIN_TIME_MS`.
- Integration role: documents why this facility exists before association and for TDLS, and exposes async/sync/cancel entry points to the rest of the MLD code.
- Risks/study notes: comments say `duration` is “in tu” while API parameters are named `*_MS`; the C file converts milliseconds to TU when building the firmware command, so keep unit boundaries straight.
