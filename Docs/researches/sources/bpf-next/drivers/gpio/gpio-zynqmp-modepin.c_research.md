# Research: sources/bpf-next/drivers/gpio/gpio-zynqmp-modepin.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-zynqmp-modepin.c`
- Purpose: exposes ZynqMP PS boot mode pins as a 4-line GPIO controller backed by platform firmware calls, not direct MMIO.
- Important symbols/config: `MODE_PINS = 4`; `zynqmp_pm_bootmode_read()`/`write()` access a packed firmware-controlled register where bits `[0:3]` select output mode, `[4:7]` reflect inputs, and `[8:11]` hold output values.
- Dependencies: Xilinx firmware PM API, platform driver, gpiolib.
- Integration role: probe allocates a bare `gpio_chip`, wires simple get/set/direction ops, and registers it as a dynamic-base gpiochip.
- Risks/study notes: `direction_input()` is a no-op, so input mode is only implicit when output-enable bits remain clear; `set_value()` reads bootmode state but ignores the read return code before composing the write; semantics are firmware-mediated, so latency/error behavior comes from the PM API rather than MMIO.
