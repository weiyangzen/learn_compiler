# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/targaddrs.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/targaddrs.h`
- Purpose: target RAM addressing and host-interest structure definition shared between host and firmware.
- Important symbols: `struct host_interest`, `HI_ITEM(item)` offset macro, many `HI_OPTION_*`, `HI_RESET_FLAG_*`, `HI_ACS_FLAGS_*`, power-save/WOW/SMPS helpers, and board-data size constants per chipset.
- Configuration: `QCA988X_HOST_INTEREST_ADDRESS` and fixed field offsets are the core ABI. The comments emphasize that positions and fixed-size types must remain stable across firmware revisions.
- Dependencies: `hw.h` and generic offset/endian assumptions; this header is consumed by BMI/diagnostic/boot code rather than transport-specific logic only.
- Integration role: central boot/runtime coordination structure for firmware options, crash dump pointers, board data, UART/debug settings, SDIO features, power save, swap flags, and memory layout hints.
- Risks/study notes: this is effectively firmware ABI, not normal C struct evolution. Any field reordering or size change would break compatibility. Several subsystems in this manifest directly read `hi_acs_flags`, `hi_failure_state`, and `hi_option_flag2`.
