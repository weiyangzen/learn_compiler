# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/mbx.h

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/mbx.h`
Purpose: mailbox register layout, protocol constants, API-version enum, and PF/VF message opcode definitions.

Important symbols/configuration: `IXGBE_VFMAILBOX_*` bits, `IXGBE_VF_RESET`, `IXGBE_VF_SET_MAC_ADDR`, `IXGBE_VF_GET_QUEUE`, `IXGBE_VF_GET_RETA`, `IXGBE_VF_FEATURES_NEGOTIATE`, `enum ixgbe_pfvf_api_rev`, and init timing constants `IXGBE_VF_MBX_INIT_TIMEOUT/DELAY`.

Dependencies: includes `vf.h`; consumed by `mbx.c` and `vf.c`.

Integration role: shared ABI contract between VF driver code and PF mailbox protocol. This header is the key to interpreting message words and capability versioning.

Risks: protocol constants are effectively firmware/driver ABI. Wrong version/opcode assumptions would break PF negotiation or silently mis-handle responses. There is also a typo in the comment for `IXGBE_VT_MSGINFO_MASK` (“exra”), but not functional.

Study notes: track version-gated features from here into `vf.c` call sites; many runtime branches are keyed directly off this enum.
