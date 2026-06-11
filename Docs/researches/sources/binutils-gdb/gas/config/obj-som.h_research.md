# Research: sources/binutils-gdb/gas/config/obj-som.h

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/obj-som.h`
Defines the SOM object-format configuration: enables `OBJ_SOM`, imports SOM/BFD headers, aliases section/subsection/symbol attribute setters to SOM backend APIs, forces separate stab sections named `$GDB_SYMBOLS$` and `$GDB_STRINGS$`, and routes `INIT_STAB_SECTION` / `obj_frob_file()` to SOM-specific implementations. Its integration role is mostly policy: it tells generic GAS that SOM needs non-BFD-expressible space/subspace attributes and post-assembly stab fixups. Risk is low in local logic but high in effect, because these macros change how generic stab and file-finalization paths behave.
