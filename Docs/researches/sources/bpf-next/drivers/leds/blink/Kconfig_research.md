# Research: sources/bpf-next/drivers/leds/blink/Kconfig

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/blink/Kconfig`
- Purpose: declares blink-controller-specific drivers that live under `drivers/leds/blink/`.
- Important symbols/configuration: `LEDS_BCM63138` enables a Broadcom SoC LED controller with DT/MMIO dependencies and defaults on `ARCH_BCMBCA`; `LEDS_LGM` enables Intel Lightning Mountain SSO LEDs/GPIO with `GPIOLIB`, `MFD_SYSCON`, DT, and x86 or `COMPILE_TEST`.
- Dependencies/integration: both depend on `LEDS_CLASS`, so they expose standard LED class devices while relying on SoC-specific hardware blinking.
- Risks/study notes: the LGM entry is not consistently tab-indented like most Kconfig content, which is cosmetic but unusual in kernel style. Functional behavior is mostly in the paired C drivers.
