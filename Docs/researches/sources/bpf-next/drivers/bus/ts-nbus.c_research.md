# Research: sources/bpf-next/drivers/bus/ts-nbus.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/bus/ts-nbus.c`
Purpose: bit-banged GPIO bus driver for Technologic Systems NBUS on TS-4600 boards, used to talk to FPGA peripherals.

Important symbols/configuration: `struct ts_nbus` stores PWM plus GPIOs for `data[8]`, `csn`, `txrx`, `strobe`, `ale`, `rdy`; exported APIs `ts_nbus_read()` and `ts_nbus_write()` perform 16-bit register transactions using 8-bit transfers; DT GPIO names are `ts,data`, `ts,csn`, `ts,txrx`, `ts,strobe`, `ts,ale`, `ts,rdy`.

Dependencies: GPIO consumer API, PWM API, OF platform population, and external consumers through `<linux/ts-nbus.h>`. Probe also requires a valid PWM period and enables the PWM fully before child population.

Integration role: the driver initializes bus GPIOs, starts the FPGA through PWM, stores `ts_nbus` in device drvdata, and then calls `of_platform_populate()` so child peripherals can retrieve the parent bus handle. Transactions serialize on `mutex lock`, toggle bus direction with `ts_nbus_set_direction()`, and use `rdy` polling for completion.

Risks: read/write completion loops are unbounded and lack timeout handling; GPIO direction changes ignore return values; `ts_nbus_remove()` only disables PWM and does not depopulate children. The protocol assumes exactly 8 data GPIOs and MSB-first 16-bit transfers.

Study notes: `ts_nbus_read()` and `ts_nbus_write()` are the protocol core. `ale` distinguishes address vs value cycles, `txrx` selects direction, `csn`/`strobe` drive transaction framing, and `rdy` is the only hardware completion signal.
