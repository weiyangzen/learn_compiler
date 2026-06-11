# Research: sources/bpf-next/include/dt-bindings/soc/rockchip,boot-mode.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/soc/rockchip,boot-mode.h`
Rockchip reboot/boot-mode magic values. `REBOOT_FLAG` occupies the high 24 bits, and boot modes add low-byte selectors (`BOOT_NORMAL`, `BOOT_BL_DOWNLOAD`, `BOOT_RECOVERY`, `BOOT_FASTBOOT`); these values likely cross firmware/kernel boundaries. Risk: the encoded magic is ABI, so deriving new values must preserve the tag scheme.
