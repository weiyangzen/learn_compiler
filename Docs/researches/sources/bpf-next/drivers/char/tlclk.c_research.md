# Research: sources/bpf-next/drivers/char/tlclk.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/tlclk.c`
- Purpose: telecom clock driver for Intel/Kontron MPCBL0010, exposing both a misc read interface for alarm events and many sysfs knobs for clock configuration.
- Important symbols: register/bitfield macros for TLCLK FPGA I/O space; `struct tlclk_alarms`; misc ops `tlclk_open/read/release`; sysfs `show_*` and `store_*` functions mutating individual register bits; IRQ handler `tlclk_interrupt()` accumulates alarm counters; `switchover_timer` finalizes switchover accounting.
- Dependencies/configuration: legacy fixed I/O base `0xa08`, BIOS-provided IRQ in `TLCLK_REG7`, `faux_device_create_with_groups()` for sysfs-only device, and a misc node `/dev/telco_clock`.
- Integration role: split control/data plane design: sysfs for one-shot configuration, blocking char read for structured alarm event delivery.
- Risks/study notes: very register-centric and lightly validated; most store handlers parse hex with `sscanf()` and write masked bits directly; `tlclk_open()` is single-user only and grabs the IRQ lazily, so the device is effectively a system-global control endpoint.
