# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/context.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/context.h`
Defines the ID/color encoding for firmware contexts and the generic add/modify/remove action enum used by MAC/PHY/binding commands. `FW_CMD_ID_AND_COLOR()` is the key helper, and the file also defines `FW_CTXT_INVALID` vs `FW_CTXT_ID_INVALID`, which matters because newer firmware may ignore color. This is small but foundational metadata; the main risk is mixing old color-aware and newer colorless semantics.
