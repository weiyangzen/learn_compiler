# Research: sources/bpf-next/drivers/misc/pci_endpoint_test.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pci_endpoint_test.c`
- Purpose: host-side test driver for PCI endpoint test functions, exposing ioctls through a misc device to exercise BARs, data transfer, interrupts, subrange mappings, and doorbells.
- Important symbols: register offsets/command/status bits, `struct pci_endpoint_test`, ioctl dispatcher `pci_endpoint_test_ioctl()`, transfer helpers `*_read/write/copy`, IRQ setup helpers, BAR test/subrange test logic.
- Dependencies: public UAPI `linux/pcitest.h`, PCI/MSI/MSI-X APIs, DMA mapping, completion/miscdevice/IDA infrastructure.
- Integration role: validation harness for endpoint-controller implementations and endpoint firmware; the EP is expected to implement the shared MMIO test protocol.
- Risks: many operations block on IRQ completion with fixed 1s timeouts and trust EP firmware status bits. `dma_set_mask_and_coherent()` return value is ignored. Doorbell path trusts BAR index/offset provided by EP. Behavior differs by device-specific `driver_data` for BAR placement/alignment.
- Study notes: protocol is register-driven: host programs SRC/DST/SIZE/FLAGS/IRQ registers, writes a command, waits for interrupt, then checks `STATUS`. `CAP_*` bits gate optional features like subrange mapping and dynamic inbound doorbells.
