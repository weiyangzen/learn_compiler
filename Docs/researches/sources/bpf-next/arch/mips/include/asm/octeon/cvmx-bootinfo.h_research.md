# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-bootinfo.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-bootinfo.h`
Purpose: Octeon bootloader-to-kernel/application ABI describing memory, clocks, board identity, and optional resources.

Important symbols/configuration:
- Versioned by `CVMX_BOOTINFO_MAJ_VER`/`MIN_VER`; current visible layout is major 1, minor 4.
- `struct cvmx_bootinfo` has separate big-/little-endian layouts to preserve the wire ABI.
- Carries stack/heap bounds, DRAM size, free-memory descriptor address, debugger flags, clocks, board type/revision/serial, MAC base/count, optional CF/LED addresses, config flags, FDT address, and extended coremask.
- `CVMX_BOOTINFO_CFG_FLAG_*` enumerate boot/config state.
- Large board/chip enums plus string helpers `cvmx_board_type_to_string()` and `cvmx_chip_type_to_string()`.

Dependencies:
- Includes `cvmx-coremask.h`.

Integration role:
- This is the handoff schema from bootloader to runtime; consumers use it to discover platform identity and boot-time resources.

Risks:
- ABI compatibility is strict; comments explicitly limit allowed structure changes.
- Endianness-specific field order means raw parsing must exactly match CPU mode.
- The string helpers return `NULL` for unknown boards and `"Unsupported Chip"` for unknown chips.

Study notes:
- Treat the struct as a serialized contract, not a normal internal kernel struct.
- The minor-version gated fields show how compatibility is extended over time.
