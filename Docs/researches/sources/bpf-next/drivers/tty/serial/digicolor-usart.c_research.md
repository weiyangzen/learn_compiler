# Research: sources/bpf-next/drivers/tty/serial/digicolor-usart.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/digicolor-usart.c`
- Conexant Digicolor USART driver with platform/DT binding, standard `uart_ops`, optional console, and a delayed-work RX polling workaround for limited FIFO interrupt behavior.
- Key symbols: `struct digicolor_port`, register map `UA_*`, work item `digicolor_rx_poll`, combined IRQ handler `digicolor_uart_int`, and startup/termios logic that enables FIFO mode and programs simple integer divisors.
- Dependencies/integration: serial core, platform IRQ/resource helpers, clock framework, delayed workqueues, and DT alias `"serial"` with compatible `"cnxt,cx92755-usart"`.
- Risks/study notes: RX completeness depends on a 100 ms polling loop because hardware cannot interrupt below half-FIFO threshold; `get_mctrl` always reports only `TIOCM_CTS`; `break_ctl` and `set_mctrl` are stubs, so modem/break support is effectively absent.
