# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_fw_if.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_fw_if.h`
- Purpose: small firmware interface constant set for Goya boot/interrupt layout.
- Important symbols: `GOYA_EVENT_QUEUE_MSIX_IDX`, `CPU_BOOT_ADDR`, SRAM/DDR FW offsets (`UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`), and `GOYA_PLL_FREQ_LOW`.
- Dependencies/integration: these constants define fixed ABI values between driver and device firmware/boot flow.
- Risks/study notes: all values are hard-coded hardware contracts; any platform variant mismatch would fail boot or IRQ routing with no type safety here.
