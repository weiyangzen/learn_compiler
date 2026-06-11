# Research: sources/bpf-next/arch/x86/kernel/early_printk.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/early_printk.c`
Implements boot-time console support for VGA, legacy serial, MMIO serial, PCI UARTs, Xen, and optional debug USB backends. Key symbols are the console backends `early_vga_console`/`early_serial_console`, serial access abstraction via static calls `serial_in`/`serial_out`, init helpers (`early_serial_init`, `early_mmio_serial_init`, `early_pci_serial_init`), and `setup_early_printk()` registered with `early_param`. Dependencies include raw port I/O, early ioremap, PCI config access, `boot_params.screen_info`, Xen console, and optional dbgp/xdbc config. Integration role is pre-driver diagnostics during early boot and kexec; risks are hand-parsed parameter strings, mixed IO-vs-MMIO UART assumptions, and mapping only 32-bit MMIO addresses in some paths. Study note: `keep` just controls whether the early console remains non-boot or is unregistered later.
