# Research: sources/bpf-next/drivers/rtc/rtc-pm8xxx.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pm8xxx.c`
- Purpose: Qualcomm PM8xxx-family PMIC RTC driver with optional “raw seconds + stored offset” mode, alarm support, and offset persistence in NVMEM or UEFI.
- Important symbols/config: `struct pm8xxx_rtc_regs` abstracts per-PMIC register locations; `allow-set-time` decides whether writes go to hardware or only update `offset`; `qcom,uefi-rtc-info` enables EFI-backed offset storage fallback.
- Dependencies: parent PMIC `regmap`, RTC core, NVMEM consumer API, optional EFI variable API, platform IRQ/wake IRQ.
- Integration role: `probe()` picks register layout from OF match, enables the RTC block, optionally loads an offset from NVMEM/UEFI, registers alarm IRQ handling, and exposes a normal RTC interface to userspace while hiding the raw/offset split.
- Risks: if `allow-set-time` is absent and neither NVMEM offset cell nor UEFI storage is available, `set_time()` can only fail. Offset is `u32`, so semantics are bounded by 32-bit second counters and wrap assumptions.
- Study notes: `pm8xxx_rtc_update_offset()` deliberately defers small drift-induced writes until shutdown to reduce flash wear. `__pm8xxx_rtc_set_time()` follows a careful multi-step write ordering mandated by the hardware.
