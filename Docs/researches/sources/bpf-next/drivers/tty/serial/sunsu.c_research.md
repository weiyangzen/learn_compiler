# Research: sources/bpf-next/drivers/tty/serial/sunsu.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/sunsu.c`
Sparc “su” serial driver for NS16550-style hardware, but also doubles as the keyboard/mouse transport for some machines via `serio`. Important pieces are the UART autoconfiguration logic in `sunsu_autoconfig`, standard serial TX/RX/modem handling, the separate keyboard/mouse IRQ path with `suncore` mouse baud detection, and console support layered on the same port objects. Dependencies include `serial_core`, `serial_reg.h`, OF platform devices, `suncore`, and optionally `serio`. Risks/study notes: the driver mixes normal TTY ports and dynamically allocated serio-only ports, global `nr_inst` ordering is significant, UART probing is invasive/legacy, and behavior diverges sharply by `su_type`; read `su_get_type`, `su_probe`, `sunsu_change_speed`, and the two interrupt handlers together.
