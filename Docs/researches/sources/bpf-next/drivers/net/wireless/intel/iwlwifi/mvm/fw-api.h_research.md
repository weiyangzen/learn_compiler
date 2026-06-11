# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/fw-api.h

Source group: `group-002815-098ca1a23aa8`
Grouped report: `Docs/researches/groups/group-002815-098ca1a23aa8_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/fw-api.h`
- Purpose: umbrella header that pulls together firmware API definition headers used by `mvm`.
- Important symbols/configuration: no logic; it is a curated include list for command/notification ABI groups such as `location.h`, `mac-cfg.h`, `phy.h`, `rx.h`, `scan.h`, `sta.h`, `tx.h`, `rfi.h`.
- Dependencies: every consumer of `fw-api.h` implicitly depends on the transitive ABI surface defined under `fw/api/*`.
- Integration role: centralizes firmware ABI exposure for source files like `mac-ctxt.c`; keeps call sites from manually including many per-group headers.
- Risks: header ordering/transitive dependency changes can create subtle compile breaks; because this is a broad umbrella, edits can expand rebuild scope.
- Study notes: for this work item, `fw/api/location.h` is the relevant downstream dependency for FTM code, and `fw/api/mac-cfg.h` / related headers matter for MAC/link context code.
