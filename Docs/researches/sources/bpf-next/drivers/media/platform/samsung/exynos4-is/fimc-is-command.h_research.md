# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-command.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-command.h`
Purpose: firmware command/reply ABI definition for the Exynos4x12 FIMC-IS block. Important symbols: host-to-ISP commands (`HIC_*`), ISP-to-host indications (`IHC_*`/`IH_REPLY_*`), scenario enums, and packed register-layout structs `is_common_regs` and `is_mcuctl_reg`. Dependencies are only basic types; consumers are `fimc-is.c` and `fimc-is-regs.c`. Integration role: stable mailbox/protocol description layered over the MCUCTL shared registers. Risks/study notes: this is firmware ABI, so numeric values and packed struct layout are compatibility-critical; there is no versioned dispatch logic beyond `FIMC_IS_COMMAND_VER`.
