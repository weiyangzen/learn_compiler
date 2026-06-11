# Research: sources/bpf-next/drivers/staging/axis-fifo/axis-fifo.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/axis-fifo/axis-fifo.c`
Misc-character-driver wrapper over the Xilinx AXI-Stream FIFO IP: maps registers, parses DT properties, resets/enables interrupts, exposes blocking/nonblocking `read`/`write`/`poll`, and wakes waitqueues from IRQ completion bits. Important symbols are the register offsets/masks, `struct axis_fifo`, `axis_fifo_parse_dt()`, and the miscdevice/debugfs plumbing; dependencies are platform/OF APIs, MMIO, IRQs, miscdevice, debugfs, and userspace copy helpers. Risks/study notes: packets must be 32-bit aligned and smaller than `tx_fifo_depth - 4`, DT requires both TX/RX widths to be exactly 32, and error recovery is reset-free except for explicit `reset_ip_core()` during probe.
