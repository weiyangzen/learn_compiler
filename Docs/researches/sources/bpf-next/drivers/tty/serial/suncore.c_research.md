# Research: sources/bpf-next/drivers/tty/serial/suncore.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/suncore.c`
Common support layer for older Sun serial drivers, not a standalone UART implementation. It exports minor-number allocation (`sunserial_register_minors`, `sunserial_unregister_minors`), OF console matching and firmware option parsing (`sunserial_console_match`, `sunserial_console_termios`), plus mouse auto-baud helpers (`suncore_mouse_baud_cflag_next`, `suncore_mouse_baud_detection`). Dependencies are `serial_core`, OF/PROM globals like `of_console_device` and `of_console_options`, and consumers such as `sunhv`, `sunsab`, `sunsu`, and `sunzilog`. Risks/study notes: `sunserial_current_minor` and the mouse-detection state are global, console matching is tightly tied to firmware naming conventions, and the termios parser is intentionally narrow and string-based.
