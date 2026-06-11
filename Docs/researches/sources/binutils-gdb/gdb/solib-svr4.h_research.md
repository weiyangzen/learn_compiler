# Research: sources/binutils-gdb/gdb/solib-svr4.h

Source group: `group-000355-1d214519c121`
Grouped report: `Docs/researches/groups/group-000355-1d214519c121_research.md`

## `sources/binutils-gdb/gdb/solib-svr4.h`

- Purpose: declaration layer for the SVR4 solib backend.
- Important symbols/configuration:
  - `lm_info_svr4`: cached runtime relocation/link-map fields, including `debug_base` as namespace identity.
  - `probe_action`: action enum used by the probe-based linker interface.
  - `svr4_solib_ops`: namespace-capable `solib_ops` subclass with overrides for relocation, event handling, symbol-file discovery, namespace queries, and direct library enumeration.
  - `link_map_offsets`: compact ABI description for `struct r_debug` and `struct link_map`.
  - Factory/registration APIs: `set_solib_svr4_ops`, `make_svr4_ilp32_solib_ops`, `make_svr4_lp64_solib_ops`.
  - TLS helpers and `svr4_find_program_interpreter`.
- Dependencies:
  - Inherits from generic `solib_ops` in `solib.h`.
  - Forward declarations cover objfiles, probes, per-pspace state, and XML transfer structs defined in `.c`.
- Integration role:
  - Defines the stable interface used by architecture code and by other GDB components such as `thread_db.c` (`svr4_fetch_objfile_link_map`).
  - Separates generic solib framework from SVR4-specific implementation.
- Risks:
  - `link_map_offsets` is the critical ABI contract; incorrect values break almost all runtime discovery.
  - Several methods are intentionally private, so cross-file extension points are limited to factories and public helpers.
- Study notes:
  - The header is compact but important: it shows exactly which SVR4 behaviors are considered part of the backend contract versus internal implementation detail.
  - Namespace support is explicit here via `supports_namespaces() -> true`.
