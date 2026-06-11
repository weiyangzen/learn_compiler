# Research: sources/bpf-next/drivers/gpu/nova-core/firmware/riscv.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/firmware/riscv.rs`
- Purpose: parses the dedicated-header firmware used for RISC-V bootloader/monitor binaries.
- Important symbols: `RmRiscvUCodeDesc`, `RiscvFirmware` with `code_offset`, `data_offset`, `manifest_offset`, `app_version`, and coherent `ucode`.
- Dependencies: `BinFirmware`, kernel coherent DMA mapping.
- Integration role: used by `GspFirmware` to load the GSP bootloader image and later write OS/app version metadata.
- Risks: only the monitor offsets are surfaced; other header fields are ignored here, so unsupported layout variants could parse but still fail later.
- Study notes: this is a simple adapter from bin blob to DMA-visible byte array plus a few offsets consumed by `GspFwWprMeta`.
