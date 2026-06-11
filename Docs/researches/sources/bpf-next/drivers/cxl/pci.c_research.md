# Research: sources/bpf-next/drivers/cxl/pci.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/pci.c`
- Main PCI transport driver for CXL Type-3 memory devices. It discovers register blocks, initializes mailbox transport, builds memdev state, configures interrupts/events, and registers the memdev on the CXL bus.
- Important symbols: mailbox send path `__cxl_pci_mbox_send_cmd()`, mailbox IRQ/poll handling, event interrupt setup, `cxl_pci_probe()`, PCI error handlers, and CPER event bridging workqueue.
- Dependencies / integration: consumes register definitions from `cxl.h` / `cxlmem.h` / `cxlpci.h`, creates `cxl_memdev_state`, then hands off to CXL-bus-side `devm_cxl_add_memdev()`. Also integrates PMU discovery, FW upload, sanitize notifier, and AER/CPER paths.
- Risks / study notes: mailbox background-command handling is subtle, especially sanitize special-casing and mutex/rcuwait synchronization. Probe accepts missing component registers but requires mailbox registers. Error recovery warns about decoder reset after SBR, which implies region corruption risk if system memory was hosted there.
