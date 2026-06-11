# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.h`
- Purpose: public declarations for CN23xx VF backend.
- Important symbols: `struct octeon_cn23xx_vf`, mailbox constants `BUSY_READING_REG_VF_LOOP_COUNT` and `CN23XX_MAILBOX_MSGPARAM_SIZE`, plus setup/handshake/FLR/tick helper prototypes.
- Dependencies: `cn23xx_vf_regs.h` and LiquidIO core types.
- Integration role: defines VF chip-private config pointer and the narrow API consumed by upper layers.
- Risks: small header, but its constants materially affect timeout/poll behavior and mailbox parameter sizing.
- Study notes: pair with the VF `.c` to see how PF handshake payload size is bounded.
