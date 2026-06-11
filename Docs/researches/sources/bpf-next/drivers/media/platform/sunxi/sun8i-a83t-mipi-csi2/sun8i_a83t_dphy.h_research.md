# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_dphy.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_dphy.h`
Provides A83T D-PHY register offsets/bitfields and the registration prototype. Important content is the control/status/analog register encoding plus `SUN8I_A83T_DPHY_CTRL_INIT_VALUE`, which pairs with controller initialization. Study note: the PHY and controller share one MMIO region through the parent device.
