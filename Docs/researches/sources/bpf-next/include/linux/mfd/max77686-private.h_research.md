# Research: sources/bpf-next/include/linux/mfd/max77686-private.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/max77686-private.h`
- Purpose: internal register maps, IRQ enums, and shared device state for MAX77686/MAX77802 PMIC+RTC support.
- Important symbols: large PMIC/RTC register enums for both chips, IRQ source/group enums, individual interrupt-number enums and bit masks, `struct max77686_dev`, and `enum max77686_types`.
- Dependencies: `i2c.h`, `regmap.h`, `module.h`, mutexes/regmap-IRQ types implied by the struct.
- Integration role: unifies two related PMICs under one internal core object with cached IRQ masks and a shared I2C/regmap interface for MFD children.
- Risks/study notes: the header defines RTC IRQ enum values starting again at zero after PMIC IRQs, so consumers must keep PMIC and RTC namespaces separate; dual-chip support means register numbering is not interchangeable despite similar naming.
