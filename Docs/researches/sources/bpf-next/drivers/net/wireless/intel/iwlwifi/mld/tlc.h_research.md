# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tlc.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tlc.h`
- Purpose: public TLC API.
- Important symbols: link/global TLC configuration functions, TLC notification handler, debug DHC send helper, and PHY-update hook.
- Integration role: used by station/link management code when STA state or channel context changes.
- Study notes: minimal surface; real semantics are in `tlc.c` and in the FW RS/TLC command definitions.
