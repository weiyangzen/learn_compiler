# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/testmode.h

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/testmode.h`
- Purpose: netlink testmode ABI definitions for MVM-specific testing hooks.
- Important symbols/configuration: `enum iwl_mvm_testmode_attrs` defines attributes carried inside `NL80211_ATTR_TESTDATA`; `enum iwl_mvm_testmode_commands` currently exposes `IWL_MVM_TM_CMD_SET_NOA` and `IWL_MVM_TM_CMD_SET_BEACON_FILTER`.
- Dependencies: no code dependencies in this file, but it is ABI-facing because enum values become userspace-visible contract.
- Integration role: this header is the schema for any testmode implementation elsewhere in the driver.
- Risks: changing enum order or semantics would break userspace tooling. The attribute set is intentionally small and appears fixed-position.
- Study notes: since only declarations are visible here, treat this as ABI surface, not behavior. Real semantics live where these attrs/commands are parsed.
