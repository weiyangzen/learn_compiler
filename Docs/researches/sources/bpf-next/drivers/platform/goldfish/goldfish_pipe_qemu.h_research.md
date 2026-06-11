# Research: sources/bpf-next/drivers/platform/goldfish/goldfish_pipe_qemu.h

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/goldfish/goldfish_pipe_qemu.h`
- Purpose: shared protocol/ABI constants for the Goldfish pipe driver and QEMU.
- Important symbols: `PipePollFlags`, `PipeErrors`, `PipeWakeFlags`, `PipeCloseReason`, `PipeRegs`, `PipeCmdCode`.
- Dependencies/config: included by the driver; comments state values must match the external QEMU header exactly.
- Integration role: hardware/host ABI definition layer for MMIO register layout and command/status semantics.
- Risks: any mismatch with emulator-side constants breaks protocol compatibility; no version negotiation happens here beyond the driver/device version register in the C file.
- Study notes: read this alongside `goldfish_pipe.c` to decode MMIO writes and returned status values.
