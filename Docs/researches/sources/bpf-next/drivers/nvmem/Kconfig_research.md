# Research: sources/bpf-next/drivers/nvmem/Kconfig

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/Kconfig`
Purpose: top-level Kconfig menu for the NVMEM framework, its sysfs interface, layout support, and concrete provider drivers.

Important configuration: `menuconfig NVMEM` gates the subsystem; `NVMEM_SYSFS` enables `/sys/bus/nvmem/devices/*/nvmem`; `source "drivers/nvmem/layouts/Kconfig"` pulls layout parsers. Every provider gets its own `config NVMEM_*` with architecture, bus, or firmware dependencies.

Dependencies/integration: used by kbuild and by `drivers/nvmem/Makefile` to decide which providers/layouts compile. Some entries `select` helper subsystems like `REGMAP_MMIO`, `QCOM_SCM`, or `NVMEM_LAYOUT_U_BOOT_ENV`.

Risks/study notes: a few providers default on when parent platform symbols are enabled; many are `COMPILE_TEST`-friendly. This file is the authoritative map of which backends are read-only vs writable only by implication from their help text, not from code.
