# Research: sources/bpf-next/drivers/tty/serial/icom.c

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/icom.c`
- Purpose: PCI `uart_driver` for IBM iSeries ICOM adapters. It owns adapter discovery, firmware download, DMA buffer setup, interrupt dispatch, and the `uart_ops` bridge to serial-core.
- Important symbols/config: `struct icom_adapter`, `struct icom_port`, `struct func_dram`, `struct statusArea`; firmware names `icom_call_setup.bin`, `icom_res_dce.bin`, `icom_asc.bin`; port-state bits like `ICOM_PORT_ACTIVE`; async format/baud mapping via `icom_acfg_baud[]`; MMIO control/int mask tables `start_proc`, `stop_proc`, `int_mask_tbl`.
- Dependencies: PCI core, serial-core, tty flip buffer, coherent DMA, firmware loader, MMIO register access. Hardware-facing logic depends on little-endian DMA descriptors (`__le16/__le32`) and fixed shared-memory layouts in `func_dram`/`statusArea`.
- Integration role: `icom_probe()` enables the PCI function, selects adapter layout, maps BAR0, requests IRQ, allocates per-port DMA rings/buffers, then registers each active port with `uart_add_one_port()`. Runtime paths are `icom_open`/`icom_close`, `icom_set_termios`, RX/TX interrupt handling, and adapter teardown through `kref`.
- Risks: several visible sharp edges. `check_modem_status()` uses a function-static `old_status`, so modem delta tracking is shared across all ports/adapters. `icom_alloc_adapter()` adds to the list using `cur_adapter_entry` after the traversal, which is unsafe when the list is empty. `icom_tx_empty()` appears inverted because it returns `TIOCSER_TEMT` when `SA_FLAGS_READY_TO_XMIT` is set. Firmware startup/error handling is stateful and timing-sensitive; failures leave ports disabled until reopened.
- Study notes: follow the lifecycle `get_port_memory()` -> `load_code()` -> `icom_startup()` -> `icom_set_termios()` -> `icom_interrupt()`. The hardware model is “CPU fills DMA descriptors in shared RAM; adapter firmware consumes them”. The receive path also synthesizes breaks from frame-error-plus-zero-byte.
