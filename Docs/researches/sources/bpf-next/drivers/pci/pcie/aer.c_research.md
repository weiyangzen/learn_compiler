# Research: sources/bpf-next/drivers/pci/pcie/aer.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/aer.c`
- Core PCIe AER service driver: initializes per-device AER state, enables reporting/ECRC, owns Root Port/RCEC AER IRQ handling, logs errors, exposes sysfs stats/ratelimits, and drives recovery via `pcie_do_recovery()`.
- Key symbols: `struct aer_info` stores per-device/rootport counters and ratelimit state; `struct aer_rpc` holds Root Port context and a FIFO of `aer_err_source`; exported helpers include `pcie_aer_is_native()`, `pci_aer_clear_*()`, `pci_print_aer()`, `aer_recover_queue()`.
- Configuration paths are heavily compile-time gated: `CONFIG_PCIE_ECRC`, `CONFIG_ACPI_APEI_PCIEAER`, `CONFIG_CXL_RAS`; runtime ownership is controlled by `pcie_ports_native`, host bridge `native_aer`, and global `pcie_aer_disable`.
- Integration/risk notes: the hard IRQ only snapshots Root Status/Error Source into a KFIFO, while the threaded IRQ resolves devices, logs, and recovers; correctness depends on PCIe config-space semantics, proper status clearing, and matching Root Port vs RCEC walks. Study the error-source discovery flow (`aer_irq()` -> `aer_isr()` -> `find_source_device()` -> `aer_process_err_devices()`) first.
