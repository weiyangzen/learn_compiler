# Research: sources/bpf-next/drivers/dpll/zl3073x/Makefile

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/Makefile`
Purpose: object composition for the core and bus-specific modules. Important config: `zl3073x-objs := chan.o core.o devlink.o dpll.o flash.o fw.o out.o prop.o ref.o synth.o`, with separate `zl3073x_i2c.o` and `zl3073x_spi.o`. Integration/risk: file list shows the driver architecture clearly; missing objects here would silently drop subsystem functionality even if code exists.
