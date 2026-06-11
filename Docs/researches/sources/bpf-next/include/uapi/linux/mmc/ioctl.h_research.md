# Research: sources/bpf-next/include/uapi/linux/mmc/ioctl.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mmc/ioctl.h`
- Purpose: IOCTL ABI for issuing raw MMC commands and command batches through block devices.
- Important symbols/deps: Core payloads are `struct mmc_ioc_cmd` and flexible-array `struct mmc_ioc_multi_cmd`; IOCTLs are `MMC_IOC_CMD` and `MMC_IOC_MULTI_CMD`; limits are `MMC_IOC_MAX_BYTES` and `MMC_IOC_MAX_CMDS`.
- Integration/risk/study notes: This is a low-level pass-through interface with explicit timeout overrides, post-sleep timing, and a 64-bit data pointer padded for 32/64-bit layout stability; reliable-write signaling overloads `write_flag` bit 31, which is easy to misuse.
