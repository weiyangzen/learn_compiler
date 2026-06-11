# Research: sources/bpf-next/drivers/fsi/fsi-master-gpio.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-master-gpio.c`
- Purpose: software bit-banged FSI master over GPIO pins, implementing the wire protocol directly in Linux.
- Important symbols: `fsi_master_gpio` state includes GPIOs, external-mode flag, delay controls, cached last address, and send/echo timings. Core protocol helpers are `serial_out`, `serial_in`, `build_ar_command`, `read_one_response`, `poll_for_response`, and `fsi_master_gpio_break`.
- Dependencies/integration: GPIO consumer API, FSI protocol constants from `fsi-master.h`, tracepoints, and FSI core master registration.
- Risks: timing-sensitive protocol is executed with local IRQs disabled around critical regions; platform jitter or incorrect GPIO polarity/latency can break communication. Optional `no-gpio-delays` materially changes timing assumptions for performance.
- Study notes: this is the easiest file for learning raw FSI protocol behavior because command/response framing is explicit and not hidden behind hardware or firmware.
