# Research: sources/bpf-next/drivers/gpu/drm/radeon/atom.h

Source group: `group-001771-e61e52a69ac1`
Grouped report: `Docs/researches/groups/group-001771-e61e52a69ac1_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/atom.h`

Purpose: this header defines the public ATOM BIOS interpreter interface, ROM/table layout constants, opcode/operand encodings, I/O mode constants, and the core driver/interpreter data structures shared with Radeon code.

Important symbols and configuration:
- ROM identity/layout macros: `ATOM_BIOS_MAGIC`, `ATOM_ATI_MAGIC_PTR`, `ATOM_ROM_TABLE_PTR`, `ATOM_ROM_CMD_PTR`, `ATOM_ROM_DATA_PTR`, plus firmware-info offsets like `ATOM_FWI_DEFSCLK_PTR`.
- Command/data table constants: `ATOM_CMD_INIT`, `ATOM_CMD_SETSCLK`, `ATOM_CMD_SETMCLK`, `ATOM_CMD_SETPCLK`, `ATOM_CMD_SPDFANCNTL`, and layout fields `ATOM_CT_*`.
- VM encoding constants: `ATOM_OP_CNT`, `ATOM_OP_EOT`, `ATOM_CASE_MAGIC`, `ATOM_CASE_END`, operand classes `ATOM_ARG_*`, source alignments `ATOM_SRC_*`, workspace pseudo-registers `ATOM_WS_*`, indirect-I/O opcodes `ATOM_IIO_*`, and I/O modes `ATOM_IO_*`.
- `struct card_info`: hardware callback interface the interpreter uses for register, indirect register, memory-controller, and PLL reads/writes.
- `struct atom_context`: persistent interpreter state, including BIOS base, command/data table offsets, indexed IIO table, execution flags/registers, mutexes, and allocated scratch memory.
- Exported API: `atom_parse`, `atom_execute_table`, `atom_execute_table_scratch_unlocked`, `atom_asic_init`, `atom_destroy`, header parsers, scratch allocator, and Radeon ATOM I2C helpers.

Dependencies:
- Kernel types and locking from `<linux/types.h>` and `<linux/mutex.h>`.
- `struct drm_device` in `card_info`.
- ABI/type definitions pulled in by `"atom-types.h"`, `"atombios.h"`, and `"ObjectID.h"`.

Integration role:
- This is the contract between the generic ATOM interpreter and Radeon driver code.
- Driver code populates `card_info` callbacks and passes a BIOS blob into `atom_parse()`, then uses the exported execution/header APIs to drive BIOS-defined sequences.

Risks and study notes:
- Many constants are wire-format ABI definitions; changing values would break BIOS decoding.
- `atom_context` mixes persistent parse state with mutable execution state, so callers must respect locking and state-reset behavior in the implementation.
- The I2C helper declarations indicate ATOM is also used outside pure command-table execution, but their implementation is not visible here.
- For study, map these constants directly against the decode paths in `atom.c`; the header is mostly the authoritative schema for the VM and BIOS table layout.
