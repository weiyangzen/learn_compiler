# Research: sources/bpf-next/drivers/tty/serial/sunhv.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/sunhv.c`
SUN4V hypervisor console driver that maps a serial port abstraction onto `sun4v_con_*` hypervisor calls instead of MMIO registers. Key pieces are the dual transport strategies in `sunhv_ops` (`bychar_ops` vs `bywrite_ops`), the IRQ-driven `sunhv_interrupt`, console writers, and `hv_probe`, which registers a single `uart_port` through the shared Sun minor allocator. It depends on hypervisor APIs, OF platform discovery, `serial_core`, and `suncore` helpers for console/minor integration. Main risks are heavy reliance on global singleton state (`sunhv_port`, `con_*_page`, `hung_up`), dummy-style `membase` usage purely to satisfy UART core expectations, and special break/hangup semantics that are coupled to hypervisor return codes; study the probe path first, then RX/TX loops, then console write variants.
