# Research: sources/bpf-next/include/uapi/linux/pmu.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pmu.h`
- Purpose/integration: PowerMac PMU command/ioctl definitions for `/dev/pmu`, covering power, RTC, battery, ADB, I2C, and sleep/backlight controls.
- Key symbols/deps: mostly command/bit constants (`PMU_*`), PMU model enums, wake/power-event enums, and ioctl definitions built on `linux/ioctl.h` such as `PMU_IOC_SLEEP`, `PMU_IOC_GET_BACKLIGHT`, `PMU_IOC_GET_MODEL`.
- Risks/study notes: comments show legacy semantics and architecture-specific scope; ioctl payload types use `size_t` in macros even when comments describe `u32*`, so 32/64-bit userspace compatibility deserves attention.
