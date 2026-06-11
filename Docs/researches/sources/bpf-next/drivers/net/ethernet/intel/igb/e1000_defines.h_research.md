# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_defines.h

Source group: `group-002513-6677f7d11ece`
Grouped report: `Docs/researches/groups/group-002513-6677f7d11ece_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_defines.h`
- Purpose: shared register-bit, NVM, PHY, PCIe, flow-control, descriptor, and error-code definitions for the `igb` shared code.
- Important symbols: global error codes (`E1000_ERR_*`), link speeds/duplex constants, control/status bits (`E1000_CTRL_*`, `E1000_STATUS_*`), PHY/NVM offsets, flow-control advertisement bits, and many family-specific register encodings consumed throughout the driver.
- Dependencies: included broadly by `e1000_hw.h` and then effectively by most `igb` shared-code files.
- Integration role: central hardware vocabulary; almost every control path in the family sources maps policy decisions onto these constants.
- Risks/study notes: large surface area and some duplicated defines near the i210 flash section; any change here has wide blast radius, so call-site grep is essential before editing.
