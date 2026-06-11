# Research: sources/binutils-gdb/sim/common/dv-cfi.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/dv-cfi.c`
- Purpose: device-tree-configurable Common Flash Interface flash model implementing a small flash state machine and Intel command-set support.
- Important symbols/config: `enum cfi_state`; metadata structs `cfi_query`, `cfi_erase_region`, `cfi_cmdset`, `cfi`; command handlers `cmdset_intel_*`; I/O callbacks `cfi_io_read_buffer` / `cfi_io_write_buffer`; device init `cfi_finish`.
- Dependencies/integration: integrates with simulator hardware framework (`hw_*`, `sim_core_*` via device attachment), can back storage with mmap/file, and exposes a `dv_cfi_descriptor`.
- Risks: only Intel command set is implemented; several behaviors are marked XXX/TODO (vendor tables, lock behavior, validation); write-buffer support fields exist in metadata but the state machine is incomplete; file write support requires `mmap`.
- Study notes: this is a good example of non-CPU device modeling inside the simulator’s device tree.
