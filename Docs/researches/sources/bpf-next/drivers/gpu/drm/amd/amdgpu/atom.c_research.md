# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atom.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atom.c`
- Implements the ATOM BIOS interpreter: parses ROM tables, extracts VBIOS metadata, indexes indirect-I/O tables, and executes ATOM bytecode against register/PLL/MC/scratch callbacks.
- Important internals are `atom_exec_context`, the operand helpers (`atom_get_src*`, `atom_get_dst`, `atom_put_dst`), `opcode_table`, `atom_iio_execute()`, `amdgpu_atom_execute_table_locked()`, and `amdgpu_atom_parse()`. Dependencies include firmware layout macros from `atom.h`, VBIOS structs from `atomfirmware.h`/`atombios.h`, card callback hooks in `struct card_info`, and kernel timing/allocation helpers.
- Integration role: this is the legacy firmware scripting engine used by display, clocks, and board-init code. Risks/study notes: several opcodes are stubbed (`repeat`, `savereg`, `restorereg`); PCI/SYSIO access modes are unimplemented; execution is firmware-driven and guarded mainly by a 20-second loop timeout plus bounds checks around PS/WS/scratch.
