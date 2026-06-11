# Research: sources/binutils-gdb/gprofng/src/Settings.cc

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/Settings.cc`
- Purpose: parses and stores default/session/view settings, especially from `.gprofng.rc`, and translates textual commands into internal flags for view mode, annotations, tabs, timeline behavior, search paths, compare mode, print mode, and load-object visibility.
- Important symbols:
  - Static command tables `comp_cmd`/`comp_vis` and `tlmode_cmd` drive string-to-flag parsing.
  - Constructors initialize defaults or deep-copy an existing `Settings`.
  - `read_rc` overloads load rc files from explicit path or from current dir, home, and system config.
  - `set_rc` tokenizes rc commands and dispatches through `Command::get_command`.
  - `set_view_mode`, `set_en_desc`, `proc_compcom`, `proc_thresh`, `proc_tlmode`, `proc_tldata`, `set_printmode`, `set_name_format`, `proc_tabs` implement the individual parsers.
  - `buildMasterTabList`, `updateTabAvailability`, `set_libexpand`, `get_lo_setting`, `set_libdefaults`, `add_pathmap` manage tab and library/path configuration state.
- Dependencies: `Command`, `Application`, `DbeSession`, `MemorySpace`, `StringBuilder`, `Emsgqueue`, `Table`, `util`, regex APIs, filesystem APIs, and many gprofng enums/types.
- Integration role: this is the configuration spine for default behavior across analysis and reporting. Many `DbeView` features later read these processed fields directly.
- Risks:
  - Precedence is subtle: `read_rc(bool)` reads current-dir rc first, then home, then system, and because most settings are “first one wins”, local settings dominate.
  - Manual string replacement often writes new heap strings without freeing old ones when overrides happen.
  - `set_libdefaults` visibly replaces `lo_expands` with a new vector without freeing the old contents first.
  - `read_rc(char *path)` allocates a temporary `Emsgqueue` and never frees it in the visible code.
  - Library visibility matches only on basename, so duplicate library names in different paths are indistinguishable.
- Study notes:
  - `ipc_or_rdt_mode` restricts rc processing to `ADDPATH` and `PATHMAP`.
  - Commentary settings combine multiple orthogonal controls: commentary-class bitmask, source visibility, source-metric visibility, hex visibility, thresholds, and compile-line flags.
  - `en_desc` supports `on`, `off`, or `=<regex>`; `check_en_desc` tests both lineage and target name.
