# Research: sources/bpf-next/arch/powerpc/sysdev/of_rtc.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/of_rtc.c`
- Purpose: instantiate platform RTC devices from OF-compatible memory-mapped RTC nodes.
- Key symbols/config: static compatibility table currently mapping `"ds1743-nvram"` to `"rtc-ds1742"`, `of_instantiate_rtc()`, and `platform_device_register_simple()`.
- Dependencies/integration/risks: small one-shot platform-device factory; it allocates `struct resource` dynamically and does not show any cleanup on error/success because ownership passes into platform-device registration.
