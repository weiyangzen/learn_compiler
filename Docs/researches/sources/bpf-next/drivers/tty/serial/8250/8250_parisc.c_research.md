# Research: sources/bpf-next/drivers/tty/serial/8250/8250_parisc.c

Source group: `group-003377-b8882d8c8a37`
Grouped report: `Docs/researches/groups/group-003377-b8882d8c8a37_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_parisc.c`
- Purpose/integration: PA-RISC bus enumerator for built-in serial blocks on Lasi/Asp/Wax/Dino, registering MEM-mapped 8250 ports discovered via the parisc device tree.
- Important symbols/deps: `serial_init_chip()` computes the register base from HPA and `sversion`, fixes up IRQ routing for some 64-bit IOSAPIC systems, maps the port, selects a clock (`7.272727 MHz` or `1.8432 MHz` for one subtype), and calls `serial8250_register_8250_port()`. Two parisc driver tables are registered: a special `lasi_driver` first, then a broader `serial_driver`, to force desired tty ordering.
- Risks/study notes: ordering is explicitly a hack to make `ttyS0` match firmware expectations on mixed Lasi/Dino systems. The code ioremaps directly in probe and only unmaps on registration failure; long-term lifetime is left to the 8250 layer / device teardown path not shown here.
