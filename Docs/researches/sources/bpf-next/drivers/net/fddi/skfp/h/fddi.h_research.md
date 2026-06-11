# Research: sources/bpf-next/drivers/net/fddi/skfp/h/fddi.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/fddi.h`
- Purpose/integration: minimal FDDI wire-format definitions: address and MAC frame structs, raw MTU sizes, FC constants, beacon types, and SK-specific indicator bits.
- Important symbols/deps: `struct fddi_addr`, `struct fddi_mac`, FC values like `FC_SMT_INFO`, `FC_BEACON`, `FC_CLAIM`, `FC_SYNC_LLC`, plus `C_INDICATOR`/`A_INDICATOR`/`L_INDICATOR`/`I_INDICATOR`.
- Risks/study notes: the codebase uses both canonical and bit-reversed address forms; `FDDI_RAW_MTU`/`FDDI_RAW` are protocol-level sizes, not socket-buffer guarantees; local indicator bits are SK extensions rather than generic FDDI semantics.
