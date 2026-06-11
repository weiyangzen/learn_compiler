# Research: sources/bpf-next/drivers/rtc/rtc-nvidia-vrs10.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-nvidia-vrs10.c`
- Purpose: I2C/PEC RTC driver for NVIDIA VRS-10 power-sequencer hardware, supporting time, alarm, and wake-from-suspend/shutdown bits.
- Important symbols: `NVVRS_REG_*`, `nvvrs_update_bits()`, alarm helpers `nvvrs_rtc_{enable,disable}_alarm()`, interrupt clear helper `nvvrs_pseq_irq_clear()`.
- Dependencies/integration: I2C driver with mandatory IRQ, OF match `nvidia,vrs-10`, SMBus byte accesses with PEC enabled.
- Risks: `nvvrs_rtc_set_alarm()` disables alarm when `!enabled` but then immediately re-enables it unconditionally, so disabled alarms appear to be re-armed; `read_alarm()` sets `enabled` based on sentinel `0xffffffff` but does not report `pending`; IRQ handler clears all interrupt-source registers, not just RTC-related bits.
- Study notes: time/alarm are stored as 32-bit seconds counters in four separate bytes; wake behavior is controlled through `RTC_WAKE` and `RTC_PU` bits in `CTL_2`.
