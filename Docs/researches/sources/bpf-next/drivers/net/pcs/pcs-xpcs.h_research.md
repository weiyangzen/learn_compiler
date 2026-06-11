# Research: sources/bpf-next/drivers/net/pcs/pcs-xpcs.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/pcs-xpcs.h`
**Purpose:** private shared definitions for the DW XPCS implementation and vendor companions. **Important symbols/config:** vendor register offsets/bitfields for USXGMII, Clause 37, EEE, reset/status, `DW_XPCS_INFO_DECLARE`, `struct dw_xpcs`, and low-level accessor prototypes. **Dependencies/integration:** included by all `pcs-xpcs*.c` files and pairs with public `<linux/pcs/pcs-xpcs.h>`. **Risks/study notes:** this file encodes the internal contract between the generic core and vendor quirk modules; the register namespace mix of standard MDIO and vendor space is central.
