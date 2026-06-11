# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ipc/hw-ish-regs.h

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/hw-ish-regs.h`
- Purpose: low-level register offsets, bit definitions, and header helpers for Intel ISH IPC/doorbell hardware.
- Important symbols: `IPC_REG_*` offsets, interrupt bits split by platform generation, `IPC_BUILD_HEADER()`, `IPC_BUILD_MNG_MSG()`, and field extractors like `IPC_HEADER_GET_LENGTH()`.
- Integration role: used by IPC code to read/write MMIO registers, build doorbell headers, interpret firmware state, and control DMA/reset/interrupts.
- Dependencies: generic kernel macros like `GENMASK`; consumed by `hw-ish.h` and `ipc.c`.
- Risks: many branches distinguish CHV vs BXT-era semantics by macro choice; misuse would corrupt interrupt handling or doorbell framing.
- Study notes: treat this as the hardware ABI document for the rest of the ISH IPC layer.
