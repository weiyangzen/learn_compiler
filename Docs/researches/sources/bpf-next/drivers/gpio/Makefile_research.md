# Research: sources/bpf-next/drivers/gpio/Makefile

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/Makefile`
- Purpose: Kbuild manifest for `drivers/gpio`, wiring core gpiolib objects and a large sorted set of controller/expander drivers behind `CONFIG_*` switches; `ccflags-$(CONFIG_DEBUG_GPIO) += -DDEBUG` enables per-file debug code at build time.
- Important configuration: core pieces include `gpiolib.o`, `gpiolib-devres.o`, legacy/OF/cdev/sysfs/ACPI helpers, `gpiolib-swnode.o`, and `gpiolib-shared.o`; composite objects are declared for `gpiolib-acpi-y` and `gpio-generic-$(CONFIG_GPIO_GENERIC) += gpio-mmio.o`.
- Integration/risk/study notes: this file is the index for which drivers can exist in a build and which support code they require; ordering is mostly maintenance-oriented, but missing/incorrect `CONFIG_` wiring here would silently exclude a driver or helper from the kernel image.
