# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/coex.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/coex.h`
Declares the BT coexistence init and notification handlers. It is a narrow API surface between generic MLD initialization/RX dispatch and the coex-specific implementation.

Low risk; useful mainly as a map of where BT state hooks into MLD. No standalone configuration logic lives here.
