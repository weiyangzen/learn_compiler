# Research: sources/binutils-gdb/binutils/cxxfilt.c

Source group: `group-000156-b6b63285201c`
Grouped report: `Docs/researches/groups/group-000156-b6b63285201c_research.md`

## `sources/binutils-gdb/binutils/cxxfilt.c`

- Purpose: standalone `c++filt`/`cxxfilt` frontend for libiberty demangling. It demangles command-line names or scans stdin, preserving non-symbol text.
- Important symbols:
  - `flags`: defaults to `DMGL_PARAMS | DMGL_ANSI | DMGL_VERBOSE`; toggled by options.
  - `strip_underscore`: initialized from `TARGET_PREPENDS_UNDERSCORE`, so configure-time target defaults affect runtime behavior.
  - `long_options[]`: supports style selection, recursion-limit toggles, parameter suppression, type demangling, help/version.
  - `demangle_it()`: strips leading `.`, `$`, and optionally `_`, then calls `cplus_demangle`.
  - `standard_symbol_characters()`: returns `"_$."` for stdin tokenization.
- Dependencies:
  - BFD/libiberty/binutils headers: `bfd.h`, `libiberty.h`, `demangle.h`, `bucomm.h`, `safe-ctype.h`, `getopt.h`.
  - Uses shared globals/utilities such as `program_name`, `print_version`, `fatal`, `expandargv`.
- Integration role:
  - Thin CLI layer over libiberty’s demangler engines and style registry.
  - Built name may vary by host; `configure.ac` selects `cxxfilt` on DOS-like hosts.
- Risks:
  - Input scanning uses a fixed local buffer `mbuffer[32767]`; overlong tokens are truncated at the scan layer.
  - Only certain demangling styles define a symbol alphabet for stdin streaming; unsupported styles trigger `fatal("Internal error...")`.
  - Usage text contains a visible typo in the recurse-limit line (`]-r|--no-recurse-limit]`), so help output is slightly malformed.
- Study notes:
  - Compare option handling with libiberty demangler flags to understand exact output changes.
  - The leading-underscore policy is target-configured, not purely user-selected.
