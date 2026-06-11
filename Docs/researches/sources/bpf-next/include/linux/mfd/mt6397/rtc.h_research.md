# Research: sources/bpf-next/include/linux/mfd/mt6397/rtc.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6397/rtc.h`
Purpose: shared RTC register definitions, bitfields, timing constants, and per-device state for MediaTek PMIC RTC support.

Important symbols/configuration: register offsets such as `RTC_BBPU`, `RTC_IRQ_STA`, `RTC_IRQ_EN`, `RTC_TC_SEC`, `RTC_AL_SEC`, and `RTC_PDN2` are relative to an RTC base address. Bit definitions include busy status, key values, alarm/low-power flags, and power-on alarm state. `RTC_WRTGR_MT6358`, `RTC_WRTGR_MT6397`, and `RTC_WRTGR_MT6323` capture per-chip write-trigger offset differences. `RTC_OFFSET_*` constants define positional indexing across consecutive time registers. `MTK_RTC_POLL_DELAY_US` and `MTK_RTC_POLL_TIMEOUT` define the BBPU polling behavior. `struct mtk_rtc_data` carries the per-chip write-trigger register, and `struct mt6397_rtc` carries runtime state.

Dependencies: uses jiffies/HZ conversion, mutex, regmap, and Linux RTC core types.

Integration role: this header abstracts the common RTC programming model while allowing chip-specific base address and `wrtgr` offset injection.

Risks: all offsets are relative, so callers must always add `addr_base` correctly. The month/year/time masks encode hardware field widths directly, so generic date conversion code must respect them. Poll timeout depends on kernel `HZ`, not a fixed wall-clock constant.

Study notes: the `RTC_OFFSET_*` sequence strongly suggests implementation code iterates over consecutive registers instead of using fully separate symbolic accesses.
