# Research: sources/bpf-next/arch/arm/nwfpe/fpa11_cpdt.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpa11_cpdt.c`
Purpose: emulation of FP load/store and load/store-multiple instructions. Important symbols: `PerformLDF`, `PerformSTF`, `PerformLFM`, `PerformSFM`, `EmulateCPDT`, plus helper loaders/storers for single/double/extended/multiple formats. Dependencies/integration: uses kernel `get_user`/`put_user`, register read/write helpers from `fpmodule.inl`, opcode decoding from `fpopcode.h`, and FPA11 storage. Risks/study notes: endian handling is explicit and easy to get wrong; write-back, pre/post-index, and PC-relative base cases are all encoded here.
