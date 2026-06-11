# Research: sources/bpf-next/drivers/rtc/rtc-pxa.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pxa.c`
- Purpose: platform RTC driver for PXA27x/PXA3xx blocks, layered partly on shared SA1100 RTC support and exposing time, alarm, update, and periodic IRQ features.
- Important symbols/config: register packing helpers `ryxr_calc()`, `rdxr_calc()`, and `tm_calc()` convert between RTC register format and `rtc_time`; `RTSR_*` bits control alarm/update/periodic interrupt paths.
- Dependencies: MMIO, platform IRQ/resources, RTC core, shared `rtc-sa1100.h` helper/subdevice setup.
- Integration role: `probe()` maps the block, opens both RTC IRQ lines, initializes the SA1100 sub-RTC state, clears interrupt enables, registers the RTC, and enables device wake capability.
- Risks: `pxa_rtc_open(dev)` is called in probe and its return value is ignored, so IRQ setup failures do not abort driver initialization. The driver mixes raw register access with the SA1100 helper layer, so failures there affect more than one abstraction boundary.
- Study notes: this driver is richer than many chip RTCs because it exposes periodic/update IRQ infrastructure and a `/proc` view of trim/divider/frequency state.
