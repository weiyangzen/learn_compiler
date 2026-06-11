# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/mbx.h

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/mbx.h`
- Purpose: mailbox register bits, message type encodings, timeout constants, and VF/PF command IDs for the VF driver.
- Important symbols/config: `E1000_V2PMAILBOX_*` ownership/status bits, `E1000_VT_MSGTYPE_{ACK,NACK,CTS}`, `E1000_VF_MBX_INIT_{TIMEOUT,DELAY}`, and VF commands like `E1000_VF_RESET`, `E1000_VF_SET_MAC_ADDR`, `E1000_VF_SET_VLAN`, `E1000_VF_SET_LPE`.
- Dependencies/integration role: shared by `mbx.c` and `vf.c` to encode control-plane requests to the PF and interpret PF responses.
- Risks/study notes: protocol is compact and bit-packed; `E1000_VT_MSGINFO_SHIFT` overloads bits 23:16 for subcommands/counts, so message constructors must preserve type bits carefully.
