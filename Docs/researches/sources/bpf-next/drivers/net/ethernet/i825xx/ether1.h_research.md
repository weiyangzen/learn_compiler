# Research: sources/bpf-next/drivers/net/ethernet/i825xx/ether1.h

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/i825xx/ether1.h`
- **Purpose:** Ether1-specific register definitions and i82586 on-card structure layouts.
- **Important symbols/config:** `struct ether1_priv`, register offsets, `scp_t`/`iscp_t`/`scb_t`, command/RFD/RBD/TBD structs, bit definitions for status and config bytes.
- **Dependencies/integration:** Included by `ether1.c` with `__ETHER1_C` to expose private helpers/macros.
- **Risks/study notes:** This is both hardware ABI description and driver-private interface; offsets and field widths are fixed by device RAM format.
