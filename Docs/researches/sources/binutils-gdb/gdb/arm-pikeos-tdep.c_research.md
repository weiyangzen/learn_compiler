# Research: sources/binutils-gdb/gdb/arm-pikeos-tdep.c

Source group: `group-000282-a4e713f0b7c3`
Grouped report: `Docs/researches/groups/group-000282-a4e713f0b7c3_research.md`

## `sources/binutils-gdb/gdb/arm-pikeos-tdep.c`
Purpose: PikeOS-specific ARM OSABI detection and minimal ABI initialization.

Important symbols/configuration:
- `arm_pikeos_init_abi(...)` only installs `arm_software_single_step`.
- `arm_pikeos_osabi_sniffer(...)` scans the BFD symbol table for `_vm_stack` or `__p4_stack` and `_vm_stack_size` or `__p4_stack_end`; both pairs imply `GDB_OSABI_PIKEOS`.
- `INIT_GDB_FILE (arm_pikeos_tdep)` registers both the ELF-flavour sniffer and the PikeOS OSABI initializer.

Dependencies:
- BFD/object support from `objfiles.h`.
- ARM target support from `arm-tdep.h`.
- OSABI registration from `osabi.h`.

Integration role:
- Since PikeOS binaries are standard ELF, this file provides the only visible platform discrimination path in this subset.
- Once detected, it applies a very small ABI delta on top of generic ARM behavior.

Risks:
- Sniffing is heuristic and symbol-table dependent; stripped binaries or non-default linker scripts may not be detected.
- Detection requires both stack-related symbols, reducing false positives but increasing false negatives.
- ABI init is intentionally sparse; any PikeOS-specific calling convention, regset, solib, or signal handling is not represented here.

Study notes:
- The sniffer runs before minimal symtabs exist, so it uses raw BFD canonicalized symbols instead of GDB symbol abstractions.
- This file is a good example of OSABI identification decoupled from ELF target flavour.
