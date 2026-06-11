# Research: sources/bpf-next/drivers/pinctrl/samsung/Kconfig

Source group: `group-003056-3f4be8516d00`
Grouped report: `Docs/researches/groups/group-003056-3f4be8516d00_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/Kconfig`
- **Purpose:** Kconfig surface for Samsung pinctrl drivers.
- **Important symbols/configuration:** `PINCTRL_SAMSUNG` is the internal common base selecting `GPIOLIB`, `PINMUX`, and `PINCONF`. User-visible entries are `PINCTRL_EXYNOS`, `PINCTRL_EXYNOS_ARM`, `PINCTRL_EXYNOS_ARM64`, and `PINCTRL_S3C64XX`.
- **Dependencies/integration:** `PINCTRL_EXYNOS` is gated by `ARCH_EXYNOS || ARCH_S5PV210 || (COMPILE_TEST && OF)` and conditionally selects the ARMv7 or ARM64 split backends. `PINCTRL_S3C64XX` has its own arch gate.
- **Integration role:** This file controls which Samsung pinctrl objects the build system includes and how the common Samsung layer fans out into architecture-specific implementations.
- **Risks:** The split between `PINCTRL_EXYNOS` and the ARM/ARM64 helper symbols means enablement bugs can come from unmet arch conditions rather than source-level errors.
- **Study notes:** Pair this with the Samsung `Makefile`: Kconfig defines symbol relationships, Makefile maps them to object files.
