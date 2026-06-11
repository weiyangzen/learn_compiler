# Research: sources/binutils-gdb/gdb/progspace.c

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/progspace.c`
Purpose: implementation of GDB program-space and address-space management, including lifecycle, objfile ownership, exec file state, and maintenance display.

Important symbols/configuration: globals `program_spaces`, `current_program_space`, `last_program_space_num`; `maybe_new_address_space`; `program_space` ctor/dtor; objfile list management (`add_objfile`, `remove_objfile`, `free_all_objfiles`); `exec_close`; `clone_program_space`; `set_current_program_space`; symbol-presence helpers; maintenance command `program-spaces`; `update_address_spaces`; `initialize_progspace`.

Dependencies/integration: central to inferiors, objfiles, solibs, target sections, breakpoint teardown, observers, and frame cache invalidation. Uses `gdbarch_has_shared_address_space` and `gdbarch_has_global_solist` to reconcile target semantics with GDB’s program/address-space model.

Risks: destructor does substantial teardown and requires the pspace not be current; switching current pspace reinitializes frame cache; `update_address_spaces` mutates sharing relationships post-connect, so consumers must not assume pspace/aspace bindings are immutable.

Study notes: the large comment in `progspace.h` is the conceptual model; this file is the operational side. The destructor and `update_address_spaces` are the highest-value functions to understand first.
