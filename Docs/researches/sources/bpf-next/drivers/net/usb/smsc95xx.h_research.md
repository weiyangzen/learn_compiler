# Research: sources/bpf-next/drivers/net/usb/smsc95xx.h

Source group: `group-002712-9c0d4a2b4422`
Grouped report: `Docs/researches/groups/group-002712-9c0d4a2b4422_research.md`

## `sources/bpf-next/drivers/net/usb/smsc95xx.h`
- Purpose: register and bit definitions for the LAN95xx family, covering system control, MAC, RX/TX status words, MII access, checksum offload, WoL filter programming, and vendor PHY extensions.
- Important symbols/configuration: `TX_CMD_A_*`/`TX_CMD_B_*` and `RX_STS_*` define USB framing metadata; `HW_CFG`, `PM_CTRL`, `INT_EP_CTL`, `MAC_CR`, `AFC_CFG`, `WUFF`, and `WUCSR` are the main operational registers; feature-related constants such as `LAN9500_WUFF_NUM` vs `LAN9500A_WUFF_NUM` influence suspend logic.
- Dependencies: included by `smsc95xx.c`; designed around kernel bit ops and fixed-width integer types.
- Integration role: provides the full device-facing ABI used by reset, data path, MDIO/PHY, multicast hashing, pause control, and wakeup filter setup.
- Risks: mixed suffix conventions (`_` on many macros) make visual mistakes easy; wakeup filter programming requires interpreting several packed register formats correctly.
- Study notes: start with `MAC_CR`, `PM_CTRL`, `WUCSR`, `MII_ADDR`, and the RX/TX command/status words; most of the C file’s logic is just sequencing these fields safely.
