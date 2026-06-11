# Research: sources/bpf-next/drivers/platform/arm64/Kconfig

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/arm64/Kconfig`
Kconfig menu for “EC-like” arm64 platform drivers. It defines `ARM64_PLATFORM_DEVICES` and individual tristates for Acer Aspire 1, Huawei Gaokun, Lenovo Yoga C630, and Lenovo ThinkPad T14s, with explicit dependency/select chains into I2C, DRM, INPUT, HWMON, LEDS, and auxiliary bus support. Integration role: this is the build-time contract that pulls the corresponding `.c` files into the kernel. Study note: all drivers allow `COMPILE_TEST`, so code paths may be built outside their native hardware families.
