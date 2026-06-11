# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc.h

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc.h`
Purpose: Shared header for ISA/PCMCIA/PCI Lab-PC drivers. It defines the common board description, runtime private state, and exported attach/detach APIs.

Important symbols/configuration: `enum transfer_type` names the three AI data-transfer modes: FIFO-not-empty, FIFO-half-full, and ISA DMA. `struct labpc_boardinfo` captures board capabilities (`ai_scan_up`, `has_ao`, `is_labpc1200`). `struct labpc_private` is central to the shared implementation: DMA/counter handles, remaining sample count, command/status register shadows, active transfer mode, and function pointers abstracting I/O-port vs MMIO byte access.

Dependencies/integration: Consumed by the ISA, PCI, PCMCIA, common, and ISA-DMA source files. The `read_byte`/`write_byte` function pointers are the key abstraction that lets one common implementation target both port-I/O and MMIO variants.

Risks/study notes: The private struct exposes a lot of mutable register shadow state; ordering between shadow updates and hardware writes matters throughout the common code. Only attach/detach prototypes are exported here; DMA helper APIs live in a separate header.
