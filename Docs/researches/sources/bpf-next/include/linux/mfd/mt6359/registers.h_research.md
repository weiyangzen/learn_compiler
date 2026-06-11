# Research: sources/bpf-next/include/linux/mfd/mt6359/registers.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6359/registers.h`
Purpose: MT6359 register definitions for IRQ/RTC/regulator support, plus a large set of field address/mask/shift macros for regulator control and readback.

Important symbols/configuration: the first part exposes key register offsets for top IRQ blocks, RTC, bucks, LDOs, analog control, and audio interrupt status. The second half is the most semantically rich part: `RG_*` macros describe programmable control fields, `DA_*` macros describe monitored/readback fields, and companion `*_MASK` / `*_SHIFT` macros define field widths. Examples include enable state, low-power bits, voltage selection fields, SSHUB-specific rails, multi-source enable switches, and force-PWM/FCCM mode controls.

Dependencies: intended for regulator and PMIC control code; also shared with RTC and IRQ users. It relies on other code to do regmap read/modify/write using these addresses and masks.

Integration role: this header is close to a hardware programming ABI for MT6359 regulators. It does more than name registers; it encodes where important fields live.

Risks: it is easy to pair the wrong mask/shift with the wrong address because the file is long and repetitive. Field widths vary by rail (`0x7F`, `0x3F`, `0xF`), so generic code must not assume one encoding. Some subsystems present here, such as VPU-related registers, are not reflected in the visible IRQ enum, so consumers need chip-specific knowledge rather than assuming one-to-one coverage.

Study notes: the presence of both `RG_` and `DA_` macros suggests a split between software-programmed setpoints and hardware-observed state. That distinction is important when reading back regulator status versus configuring it.
