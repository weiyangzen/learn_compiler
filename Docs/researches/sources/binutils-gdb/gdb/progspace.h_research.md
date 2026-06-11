# Research: sources/binutils-gdb/gdb/progspace.h

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/progspace.h`
Purpose: main interface and data model for GDB program spaces and address spaces.

Important symbols/configuration: `address_space` refcounted object plus `registry_fields`; `address_space_ref_ptr`; `program_space` class with objfile/solib/target-section ownership, exec file metadata, symbol-file pointer, solib change caches, `registry_fields`, and helper methods for symbols, objfiles, target sections, entry point, and solib providers. Exposes `program_spaces`, `current_program_space`, `initialize_progspace`, `clone_program_space`, `set_current_program_space`, `maybe_new_address_space`, `update_address_spaces`, and RAII `scoped_restore_current_program_space`.

Dependencies/integration: sits at the boundary among inferiors, breakpoints, solib handling, symbol readers, and targets. Comments document multiple sharing topologies: normal Unix, fork/vfork, shared-address-space targets, and “global symbols but private address spaces” targets.

Risks/study notes: this is a core ownership type; many modules store per-pspace registry data, so lifecycle correctness matters. The comments are essential design documentation, not just background.
