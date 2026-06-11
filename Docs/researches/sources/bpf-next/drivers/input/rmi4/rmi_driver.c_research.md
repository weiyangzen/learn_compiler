# Research: sources/bpf-next/drivers/input/rmi4/rmi_driver.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_driver.c`
- Purpose: physical RMI device driver core; performs initial reset, scans the PDT, counts/allocates IRQ resources, creates function devices, manages interrupt fanout, suspend/resume, register-descriptor parsing, and top-level input device setup.
- Important symbols/config: PDT scanning (`rmi_scan_pdt()`, `rmi_read_pdt_entry()`), interrupt setup (`rmi_probe_interrupts()`, `rmi_irq_init()`, `rmi_process_interrupt_requests()`), function creation (`rmi_create_function()`, `rmi_init_functions()`), reset/config orchestration, and register-descriptor helpers.
- Dependencies/integration/risk: depends on `rmi_bus`, irqdomain, kfifo-based ATTN staging, input core, and F01/F34 helper hooks; integrates as the single physical driver bound to every registered transport device; risk areas are complex startup ordering, bootloader-mode handling, FIFO-backed interrupt data lifetime, bitmap-sized IRQ memory layout, and many paths that continue after recoverable initialization failures.
