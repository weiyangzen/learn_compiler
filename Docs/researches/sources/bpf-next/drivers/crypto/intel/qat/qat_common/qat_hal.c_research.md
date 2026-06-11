# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_hal.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_hal.c`
- Purpose: low-level QAT hardware abstraction for acceleration engines. It handles CSR access, reset/clock bring-up, mode programming, ustore/uword writes, micro-instruction execution, register access emulation, and chip-family-specific initialization.
- Important symbols: `qat_hal_chip_init()` selects per-device register layout and feature flags from PCI IDs; `qat_hal_clr_reset()` brings AEs out of reset and seeds baseline CSR state; `qat_hal_wr_uwords()` writes ECC-protected ustore words; `qat_hal_exec_micro_inst()` temporarily hijacks a context to run microcode for register/memory initialization.
- Dependencies: firmware loader handle structures, HAL/UCLO register macros, ADF MMIO helpers, PCI device IDs, and many chip-specific constants.
- Integration role: foundational layer below `qat_uclo.c`; firmware parsing/loading code depends on these helpers to program AE state, local memory, next-neighbor mode, and instruction store.
- Risks: extensive polling loops and timeout-based error handling make bring-up sensitive to hardware timing; the state save/restore logic in micro-instruction helpers is complex and easy to break; behavior depends heavily on `chip_info` being populated correctly for each PCI ID.
- Study notes: the static `inst`/`inst_4b` arrays are tiny microprogram templates used to clear GPRs and batch-initialize local memory, not firmware payloads themselves.
