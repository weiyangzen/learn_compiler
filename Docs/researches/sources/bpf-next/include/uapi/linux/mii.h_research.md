# Research: sources/bpf-next/include/uapi/linux/mii.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mii.h`
- Purpose: Classic UAPI for MII/PHY register numbers, link advertisement bitfields, and the ioctl payload used by Ethernet PHY tooling.
- Important symbols/deps: Depends on `linux/types.h` and `linux/ethtool.h`; defines register addresses like `MII_BMCR`, register bit masks like `BMCR_*`, `BMSR_*`, advertisement/LPA fields, and `struct mii_ioctl_data`.
- Integration/risk/study notes: This header is a dense hardware bitfield catalog with overlapping semantics for copper, 1000BASE-X, and SGMII fields reusing the same bit positions; study register groups by register, not by macro name alone, to avoid conflating media types.
