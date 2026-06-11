# Research: sources/bpf-next/drivers/mfd/qnap-mcu.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/qnap-mcu.c`
- Purpose: serdev-based core driver for QNAP NAS MCU firmware, providing a simple command/reply transport, system poweroff hook, and MFD child creation.
- Important symbols/config: fixed command/reply sizing constants, `struct qnap_mcu_reply` for one in-flight response, XOR checksum helpers, `qnap_mcu_exec()`/`qnap_mcu_exec_with_ack()` exported transport APIs, and per-model `qnap_mcu_variant` data (baud, drive count, fan PWM limits, USB LED support).
- Dependencies: serdev, sys-off framework, MFD core, OF matching, and public header `<linux/mfd/qnap-mcu.h>`.
- Integration role: probe opens/configures the UART, queries firmware version with `%V`, registers a `SYS_OFF_MODE_POWER_OFF_PREPARE` callback that sends `@C0`, attaches variant data as platform data to four child devices, and adds those children with `devm_mfd_add_devices()`.
- Risks: `qnap_mcu_cells[]` is global mutable state updated in probe, so concurrent instances would race and overwrite per-variant platform data; the receive path supports only one expected reply at a time under `bus_lock`; transport treats special 2-byte `@8`/`@9` payloads as MCU error frames.
- Study notes: unlike more complex framed protocols, this one only appends an XOR checksum byte to raw command bytes and waits up to 500 ms for a fixed-length reply including checksum.
