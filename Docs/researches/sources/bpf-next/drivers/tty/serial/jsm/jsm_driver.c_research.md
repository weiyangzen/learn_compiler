# Research: sources/bpf-next/drivers/tty/serial/jsm/jsm_driver.c

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/jsm/jsm_driver.c`
- Purpose: common PCI probe/remove and error-recovery layer for Digi JSM boards, plus `uart_driver` registration.
- Important symbols/config: `jsm_uart_driver`, PCI ID table `jsm_pci_tbl`, `jsm_probe_one()`, `jsm_remove_one()`, AER callbacks, module param `jsm_debug`, and board classification logic that chooses Classic vs Neo backend and BAR layout.
- Dependencies: PCI core/AER, serial-core, shared structs in `jsm.h`, and common helpers `jsm_tty_init()`, `jsm_uart_port_init()`, `jsm_remove_uart_port()` defined elsewhere.
- Integration role: maps PCI resources, selects `bd_ops`, sets UART offset/dividend, requests shared IRQ through the backend ISR, initializes tty/uart-port objects, and hooks the board into PCI driver lifetime.
- Risks: explicit comment notes a leak path if `jsm_uart_port_init()` fails after `jsm_tty_init()`. Device-ID switches reference names not defined in the visible header snippet, so this file clearly depends on more shared definitions outside the prompt. Resource setup differs sharply between Classic and Neo, including legacy `outb()` interrupt enable on Classic.
- Study notes: this file is the control-plane entry; pair it with `jsm.h` to see how board-level state is prepared before backend UART logic starts.
