## `sources/binutils-gdb/ld/ldlang.h`
- Purpose: central AST/state header for linker-script handling. It defines statement node types, memory-region tracking, input-file descriptors, PHDR/nocrossref/orphan helpers, and the public `lang_*` API used across parse, layout, and write phases.
- Important symbols: `lang_statement_union_type` is the core tagged union; `lang_output_section_statement_type` carries output-section placement state, region/LMA expressions, PHDR bindings, flags, and duplicate/overlay behavior; `lang_input_statement_type` models each input file/member plus plugin/archive-related flags; `lang_memory_region_type` captures `MEMORY` script regions.
- Configuration/state: many globals expose linker-wide mutable script state, including `statement_list`, `file_chain`, `input_file_chain`, `lang_os_list`, `input_flags`, `enable_linker_version`, `delete_output_file_on_failure`, `entry_symbol`, `current_dynamic_list_p`.
- Dependencies: tightly coupled to BFD types (`bfd`, `asection`, `bfd_vma`, reloc/howto types), linker expression trees (`etree_type`/`etree_union`), ELF versioning structs, and CTF hooks.
- Integration role: parser/lexer build these nodes; `lang_process`, `lang_size_sections`, orphan placement, map output, CTF late hooks, and final write all consume this shared representation.
- Risks/study notes: this header exposes a very stateful design with many globals and bitfields. Pay attention to subtle flags like `just_syms`, `whole_archive`, `claim_archive`, `dup_output`, `align_lma_with_input`, and the distinction between `file_chain` vs `input_file_chain`. Inline helpers like `lang_statement_append` assume caller passes the correct embedded `next` field address.

## `sources/binutils-gdb/ld/ldlex-wrapper.c`
- Purpose: tiny build wrapper that forces `sysdep.h` to be included before generated `ldlex.c`.
- Important symbols/configuration: no local API; simply `#include "sysdep.h"` then `#include "ldlex.c"`.
- Dependencies: relies on flex output in `ldlex.c` including `stdio.h` too early; `sysdep.h` must run first so `config.h`-controlled ABI macros like `_FILE_OFFSET_BITS` take effect.
- Integration role: build-system glue for the lexer compilation unit.
- Risks/study notes: this file exists purely to stabilize compilation environment; if lexer generation changes, this ordering dependency is easy to miss.

## `sources/binutils-gdb/ld/ldlex.h`
- Purpose: public lexer/parser interface header for linker command files and command-line parsing support.
- Important symbols: very large `enum option_values` assigns stable numeric IDs for long options without short forms; `input_type` selects lexer/parser mode (`input_script`, `input_mri_script`, `input_version_script`, `input_dynamic_list`, `input_defsym`, etc.); exports `parser_input`, `lineno`, `lex_string`.
- Dependencies: `<stdio.h>` plus generated lexer/parser code (`ldlex.l`, `lexsup.c`, `ldgram`).
- Integration role: `lexsup.c` uses the option enum for `getopt`; `ldmain.c`/parsers switch lexer modes before calling `yyparse`; diagnostics in `ldmisc.c` use `lineno`/`ldlex_filename()`.
- Risks/study notes: the option enum is effectively ABI between option table, parser, emulation backends, and generated sources. Many values are conditionally compiled or reserved for target emulation templates, so reordering is dangerous.

## `sources/binutils-gdb/ld/ldmain.c`
- Purpose: main driver for GNU `ld`. It initializes BFD/linker state, parses command line and scripts, loads plugins, runs processing/writing phases, emits map/stats/dependencies, and controls cleanup/error policy.
- Important symbols: globals such as `program_name`, `ld_sysroot`, `output_filename`, `default_target`, `verbose`, `version_printed`, `demangling`, `command_line`, `config`, and the central `link_info`. `link_callbacks` wires BFD callbacks to local handlers like `multiple_definition`, `undefined_symbol`, `reloc_overflow`, and CTF hooks.
- Configuration flow: `main()` seeds defaults for `config` and `link_info`, pre-parses sysroot/emulation, runs `parse_args`, loads plugins, parses default or explicit scripts, finalizes script state with `lang_final`, then runs `lang_process` and `ldwrite`.
- Dependencies: heavy integration with BFD, libiberty, CTF, lexer/parser, emulation layer (`ldemul_*`), file/script handling, constructors, plugin subsystem, map/nocrossref/CTF helpers.
- Integration role: owns lifecycle and error semantics. `xatexit` cleanup deletes failed outputs, removes temp object-only files, and invokes plugin cleanup. It also controls phase accounting for `--stats`.
- Notable behaviors: `get_sysroot()` scans argv before full parse; `get_emulation()` heuristically interprets `-m`; version/script verbosity can dump internal or external linker scripts; `--force-exe-suffix` manually copies output to `.exe`; dependency tracking writes makefile-style outputs.
- Risks/study notes: global mutable state is pervasive. Callback behavior can change link success by toggling `config.make_executable`. Plugin claiming in `add_archive_element()` mutates input BFDs mid-flow. The phase-statistics code is careful but fragile if starts/stops are unbalanced.

## `sources/binutils-gdb/ld/ldmain.h`
- Purpose: extern declarations and small policy macros shared from `ldmain.c`.
- Important symbols: exports global runtime state (`program_name`, `ld_sysroot`, `link_info`, `verbose`, `output_filename`, etc.) plus helpers like `add_ysym`, `add_wrap`, `add_ignoresym`, `add_keepsyms_file`, `track_dependency_files`.
- Configuration macros: relaxation state is encoded in `link_info.disable_target_specific_optimizations`; macros such as `RELAXATION_ENABLED_BY_USER`, `DISABLE_RELAXATION`, `ENABLE_RELAXATION` hide that encoding.
- Dependencies: depends on `struct bfd_link_info` and `SUPPORT_ERROR_HANDLING_SCRIPT`.
- Integration role: convenience access point for modules that need linker-global policy or to flip relaxation due to errors.
- Risks/study notes: the relaxation macros are semantically important and non-obvious; the integer encoding has more than boolean meaning.

## `sources/binutils-gdb/ld/ldmisc.c`
- Purpose: diagnostics and misc utilities. It implements the linker’s custom printf-like formatter, warning/error/fatal reporting, map-output helpers, unknown-option warning queueing, abort/assert handling, and percent-decoding utility.
- Important symbols: `vfinfo()` interprets linker-specific format codes (`%C`, `%D`, `%H`, `%pB`, `%pT`, `%X`, `%E`, etc.); `einfo`, `info_msg`, `fatal`, `minfo`, `lfinfo` are the main reporting entrypoints. `percent_decode()` decodes `%xx` and custom `%[name]` tokens.
- Dependencies: BFD for symbol/line lookups and demangling context, lexer globals for script-source diagnostics, `ldmain` globals for `program_name`, `demangling`, `link_info`, `config`.
- Integration role: nearly every module routes user-visible diagnostics through here. Map output and archive/member provenance formatting also live here.
- Notable behavior: `%X` marks link failure by setting `config.make_executable = false`; warnings can be globally suppressed or promoted to fatal by config; `%C`/`%H` cache last function context to reduce repeated “in function” prefixes.
- Risks/study notes: `vfinfo()` manually pre-scans varargs types into a fixed 9-slot array, so format/argument mismatches are dangerous. The formatter mixes BFD lookups, demangling, and script source metadata, making it a key place to understand linker diagnostics.

## `sources/binutils-gdb/ld/ldmisc.h`
- Purpose: public declarations/macros for diagnostics and small misc helpers.
- Important symbols: declares `vfinfo`, `einfo`, `fatal`, `minfo`, `info_msg`, `lfinfo`, command-line warning queue functions, `percent_decode`.
- Configuration: `ASSERT`/`FAIL` route through `info_assert`, giving linker-style fatal diagnostics instead of raw `assert(3)`.
- Integration role: shared utility header used across linker subsystems for consistent reporting.
- Risks/study notes: `fatal` is marked `ATTRIBUTE_NORETURN`; code using `ASSERT` depends on linker-specific fatal behavior, not standard debug-only assertions.

## `sources/binutils-gdb/ld/ldver.c`
- Purpose: prints linker version/copyright/emulation support text.
- Important symbols: `ldversion(int noisy)` uses bit flags: `2` for GNU-standard copyright/warranty text, `1` for supported emulations.
- Dependencies: BFD version string, emulation table `ld_emulations`, translation macros.
- Integration role: called from `lexsup.c` for `-v`, `-V`, `--version`, and verbose modes.
- Risks/study notes: simple, but output format is user/tool-facing and likely relied on by scripts.

## `sources/binutils-gdb/ld/ldver.h`
- Purpose: declaration header for `ldversion`.
- Integration role: lets option parsing and other front-end code call version output without including implementation details.
- Study notes: trivial header; no additional policy/state.

## `sources/binutils-gdb/ld/ldwrite.c`
- Purpose: converts linker-script statements and section mappings into BFD `link_order` chains, optionally splits oversized output sections, then invokes `bfd_final_link`.
- Important symbols: `build_link_order()` handles statement kinds that produce bytes/relocs/indirections/padding; `split_sections()` enforces `--split-by-reloc` / `--split-by-file`; `clone_section()` synthesizes split output sections and section symbols.
- Dependencies: consumes `statement_list` via `lang_for_each_statement`, reads `link_info`, `config.split_by_*`, statement structs from `ldlang.h`, and BFD section/link-order APIs.
- Integration role: final bridge between linker-script AST/layout state and backend emission.
- Notable behavior: data statements honor endianness quirks for “unknown endian” targets; reloc statements may target sections or symbols; input sections with `SEC_NEVER_LOAD` become fill data rather than indirect mappings.
- Risks/study notes: section splitting mutates link-order chains and output sections in place; unsplittable names (`.stab*str`, `$GDB_STRINGS$`) are special-cased. `clone_section()` also creates/defines a corresponding section symbol in the linker hash, so split logic affects symbol space as well as layout.

## `sources/binutils-gdb/ld/ldwrite.h`
- Purpose: declaration header for `ldwrite()`.
- Integration role: lets `ldmain.c` trigger final write phase.
- Study notes: minimal API surface; all complexity is internal to `ldwrite.c`.

## `sources/binutils-gdb/ld/lexsup.c`
- Purpose: command-line option parser and `--help` generator for `ld`.
- Important symbols: `ld_options[]` is the master option table, combining long/short options, help text, argument shape, and dash-handling policy; `parse_args()` builds `getopt` tables dynamically, handles emulation extension hooks, and mutates global `config`, `command_line`, `input_flags`, and `link_info`.
- Configuration handling: parses major linker modes (`-r`, `-shared`, `-pie`), script-related options, symbol policies, plugin options, dynamic-list/version-script input, map/stats/dependency output, orphan handling, relaxation, CTF, unresolved-symbol policy, and many target-neutral switches.
- Dependencies: tightly coupled to `ldlex.h` option IDs, `ldmain`/`ldlang`/`ldfile`/`ldemul` globals and APIs, BFD policy enums, plugin support, demangler, generated parser.
- Integration role: this is the primary front-end normalization layer before script parsing and main processing. It also translates some legacy/ambiguous syntax (`-G`, `-lfoo`, grouped short options, `-R` directory vs file).
- Notable behavior: `ldemul_parse_args` and `ldemul_handle_option` allow target emulations to participate; `OPTION_EXPORT_DYNAMIC_SYMBOL[_LIST]` is conditionally merged into `dynamic_list` based on output kind and symbolic options; missing `--end-group` is auto-repaired with a warning.
- Risks/study notes: dense state machine with many global side effects. Order matters: some options parse scripts immediately via `yyparse()`, some defer effects until post-loop normalization. The single-dash long-option support and ambiguity fixes are historically motivated and easy to break.

## `sources/binutils-gdb/ld/libdep_plugin.c`
- Purpose: sample/specialized linker plugin that reads `__.LIBDEP/ ` members from archives and injects additional `-l`/`-L` dependencies through the plugin API.
- Important symbols: cached transfer-vector hooks (`tv_register_claim_file`, `tv_add_input_library`, `tv_set_extra_library_path`, etc.); `get_libdeps()` scans archive headers manually; `parse_libdep()` tokenizes a dependency line with simple quote handling; registered hooks are `onclaim_file`, `onall_symbols_read`, `oncleanup`.
- Dependencies: linker plugin API (`plugin-api.h`), low-level fd operations (`read`, `lseek`), archive format layout, linker-supplied message and add-library callbacks.
- Integration role: runs as a plugin, not normal linker core. It accumulates dependency records during claim-file callbacks and only adds new libraries/search paths after all symbols are read.
- Risks/study notes: archive parsing is manual and narrow: it looks only for a member with fixed name `__.LIBDEP/ `. `parse_libdep()` only understands quoting/whitespace, not shell escapes. `prevfile` avoids duplicate processing but assumes repeated callbacks are by identical filename.

## `sources/binutils-gdb/ld/mri.c`
- Purpose: builds linker-script statements from MRI-style linker script commands.
- Important symbols: linked lists of `section_name_struct` hold MRI directives for ordering, aliasing, address assignment, “only load”, alignment, and subalignment. `mri_draw_tree()` converts accumulated MRI directives into normal `lang_*` output-section/wildcard statements exactly once.
- Dependencies: expression builder (`etree_type`, `exp_nameop`, `exp_assign`, `exp_intop`), `lang_*` script AST API, wildcard structures, libiberty allocation helpers.
- Integration role: compatibility layer translating MRI syntax into the standard linker-script internal representation, plus direct effects like `mri_load()` adding input files and `mri_name()`/`mri_format()` setting output properties.
- Notable behavior: duplicate section directives replace older ones via `lookup()`. `mri_draw_tree()` merges address directives into order, honors `only_load`, synthesizes wildcard selectors, and maps aliases to the same output section. `mri_format()` only recognizes `"S"` -> `"srec"`.
- Risks/study notes: state is mostly static globals (`base`, `order`, `done_tree`), so this is not reentrant. `symbol_truncate` is settable but not used in the visible code, suggesting behavior depends on unseen parser/use sites. `done_tree` means later MRI directives after tree emission would be ignored.

## `sources/binutils-gdb/ld/mri.h`
- Purpose: declaration header for MRI-script translation helpers.
- Important symbols: exports MRI command handlers like `mri_output_section`, `mri_only_load`, `mri_base`, `mri_order`, `mri_alias`, `mri_public`, `mri_draw_tree`.
- Integration role: parser actions for MRI grammar call into these functions to accumulate and materialize the equivalent standard linker-script tree.
- Study notes: thin façade over the static-state implementation in `mri.c`; understanding behavior requires reading `mri_draw_tree()` and the list-merging helpers.
