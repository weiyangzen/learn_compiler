# Research: sources/bpf-next/drivers/char/sonypi.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/sonypi.c`
- Purpose: large Sony VAIO programmable I/O driver handling hotkeys, jog dial, camera/bluetooth power, battery/brightness/fan ioctls, event queuing, and optional input-device reporting.
- Important symbols: global `sonypi_device`; event decoding tables by model/type (`sonypi_eventtypes`, `sonypi_inputkeys`); low-level EC/SMM-like accessors `sonypi_ec_read/write`, `sonypi_call1/2/3`; enable/disable sequences per model; IRQ handler `sonypi_irq`; misc-device ops backed by KFIFOs; input workqueue `input_keyrelease`.
- Dependencies/configuration: heavily model-specific via PCI IDs, DMI, ACPI presence, legacy I/O ports, and module params (`minor`, `verbose`, `fnkeyinit`, `camera`, `compat`, `mask`, `useinput`, `check_ioport`); optional ACPI helper platform driver.
- Integration role: combines platform probing, EC/PCI programming, interrupt routing, misc char ABI, and input subsystem publication into one monolithic legacy driver.
- Risks/study notes: broad hardware surface and many magic constants make this fragile; shared global singleton state limits multi-instance reasoning; event decoding is table-driven but model-dependent, so unknown events are expected and silently consumed except at higher verbosity.
