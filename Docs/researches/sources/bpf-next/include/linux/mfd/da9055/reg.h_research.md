# Research: sources/bpf-next/include/linux/mfd/da9055/reg.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/da9055/reg.h`
- Purpose: complete DA9055 register and bitfield definition header.
- Important symbols: register addresses for system/event/GPIO/regulator/ADC/RTC/OTP/config/general-purpose ID blocks; field macros for status, fault log, IRQ masks, control settings, regulator voltage/range encoding, ADC scaling, RTC encoding, and misc configuration.
- Dependencies/integration: companion ABI header for `da9055/core.h`; child drivers use these masks to implement regulator, RTC, HWMON, and input functionality.
- Risks: some comments reference `DA9044` or mixed naming, showing copy/reuse from related chips. There is also a typo `REGUALTOR` in macros. Those do not break ABI but indicate maintainability issues. Voltage-range constants are encoded as engineering-unit tables, so off-by-one mistakes will be user-visible.
- Study notes: the header is relatively systematic: each register has address macro, then a block of field macros. The regulator voltage sections are especially important for understanding selector-to-uV mappings.
