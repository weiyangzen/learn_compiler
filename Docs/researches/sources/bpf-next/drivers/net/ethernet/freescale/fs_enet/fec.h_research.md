# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/fec.h

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/fec.h`
Purpose: small FEC-specific register/bit definition header shared by FEC MAC and MDIO code. Important symbols: interrupt bits `FEC_ENET_*`, control bits `FEC_ECNTRL_*`, receive/transmit mode bits `FEC_RCNTRL_*`/`FEC_TCNTRL_*`, and `FEC_RESET_DELAY`. Dependencies/integration: consumed by `mac-fec.c` and `mii-fec.c`. Risks/study notes: several bits are reused across legacy FEC variants; the actual register layout differences are handled in `fs_enet.h`.
