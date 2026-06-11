# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.h

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.h`
- Purpose: mailbox protocol/header file defining MMIO constants, PF/VF message IDs, API-version negotiation enums, feature bits, and the `ixgbe_mbx_operations` interface.
- Important symbols: `IXGBE_VFMAILBOX_SIZE`; PF mailbox bits (`IXGBE_PFMAILBOX_*`); interrupt cause masks (`IXGBE_MBVFICR_*`); message flags (`IXGBE_VT_MSGTYPE_ACK/NACK/CTS`, `IXGBE_VT_MSGINFO_*`); VF requests such as `IXGBE_VF_SET_MAC_ADDR`, `IXGBE_VF_GET_QUEUES`, `IXGBE_VF_FEATURES_NEGOTIATE`; `enum ixgbe_pfvf_api_rev`.
- Dependencies/config: includes only `linux/types.h`; PF init declaration is gated by `CONFIG_PCI_IOV`; exports `mbx_ops_generic` defined in `ixgbe_mbx.c`.
- Integration role: shared contract between mailbox transport and SR-IOV policy code. The message IDs here are decoded in `ixgbe_sriov.c`, and feature/version gates are enforced there.
- Risks: protocol evolution is append-only by comment for `enum ixgbe_pfvf_api_rev`; consumers must preserve numeric stability. Feature mask currently advertises only `IXGBEVF_PF_SUP_IPSEC` despite another defined bit.
- Study notes: this file is the protocol vocabulary; understanding `msgbuf[0]` layout (`type | ack/nack/cts | msginfo`) is essential before following VF request handling.
