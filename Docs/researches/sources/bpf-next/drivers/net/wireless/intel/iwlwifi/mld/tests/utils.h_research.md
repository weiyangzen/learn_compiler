# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.h`
- Purpose: declarations and macros for the KUnit test harness plus canned channels/chandefs.
- Important symbols: allocation/assert macros, `struct iwl_mld_kunit_link`, `CHANDEF_LIST` with predefined 2/5/6 GHz channel defs, packet creation helper macro, and utility prototypes.
- Integration role: keeps tests declarative by centralizing shared topology/channel fixtures.
- Study notes: the fixed chandefs are also validated by a small KUnit suite at the bottom of `utils.c`.
