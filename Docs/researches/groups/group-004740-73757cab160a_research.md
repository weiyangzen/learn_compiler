## `sources/libabigail/src/abg-symtab-reader.cc`
Purpose: implements `abigail::symtab_reader::symtab` loading and query logic for ELF symbol tables, plus `symtab_filter::matches`. It builds name/address lookup tables, tracks undefined/public/kernel-exported symbols, and normalizes architecture-specific symbol addresses.

Important symbols/configuration: `symtab::load/load_`, `lookup_symbol`, `function_symbol_is_exported`, `variable_symbol_is_undefined`, `update_main_symbol`, `setup_symbol_lookup_tables`, `update_function_entry_address_symbol_map`, `add_alternative_address_lookups`, and `collect_undefined_fns_and_vars_linkage_names`. Linux-kernel-specific handling recognizes `__ksymtab_*`, `__crc_*`, and `__kstrtabns_*`; PPC entry-address lookup, ARM32 thumb-bit clearing, ARM64 top-byte/tag canonicalization, and `.cfi` alternate lookups are all explicitly encoded.

Dependencies: heavily depends on `abg-elf-helpers.h` for ELF classification/address adjustment/version/CRC helpers, `abg-ir.h` types via `elf_symbol`, libelf/GElf APIs, and `filtered_symtab` from the header. It also consumes a suppression predicate so callers can exclude symbols from the public iteration set without removing them from lookup maps.

Integration role: this is the main bridge from raw ELF `.symtab` data into libabigail’s internal `elf_symbol` model. Other readers can then query exported/undefined symbols deterministically via sorted `symbols_`, name maps, and address maps.

Risks: behavior relies on many `ABG_ASSERT`s for invariants like unique kernel metadata and valid section offsets, so malformed or unexpected binaries may abort in assert-enabled builds. Suppressed symbols remain discoverable through lookup maps, which is intentional but easy to misuse. `lookup_undefined_variable_symbol` is slower than the function version because it re-filters the whole symtab instead of using `undefined_var_symbols_`.

Study notes: follow the load flow in order: raw ELF scan, kernel metadata collection, `elf_symbol::create`, alias/address-table construction, suppression pass, alternate-address pass, then post-processing for ksymtab/CRC/namespace decoration. The PPC and kernel branches are the main ABI-sensitive logic.

## `sources/libabigail/src/abg-symtab-reader.h`
Purpose: declares the symbol-table reader API, filtering iterator, and range wrapper used to traverse `elf_symbol` collections with lazy filtering.

Important symbols/configuration: `symtab_filter` stores optional boolean criteria for functions, variables, public symbols, undefined symbols, and kernel-exported symbols. `symtab_iterator` subclasses the underlying `elf_symbols::const_iterator` and advances with `skip_to_next()`. `symtab` exposes `begin(filter)`, `end()`, name/address lookup APIs, undefined/exported-symbol queries, factory `load` overloads, and `update_main_symbol`. `filtered_symtab` is the range-for proxy.

Dependencies: pulls in `<gelf.h>`, `abg-cxx-compat.h` for `abg_compat::optional`, and `abg-ir.h` for `elf_symbol`, `elf_symbols`, `environment`, and related typedefs.

Integration role: this header defines the public-ish internal contract consumed by ELF readers and tests. The API is shaped around immutable post-construction usage, with symbol filtering done at iteration time rather than by materializing filtered containers.

Risks: `symtab_iterator` stores `const symtab_filter&`; safe usage depends on the filter outliving the iterator. `filtered_symtab` avoids that by owning a copy, but direct `begin(filter)` callers need to respect lifetime. `get_size()`-style APIs do not exist here, so callers rely on `has_symbols()` plus iteration/lookup.

Study notes: the core design is “precompute all symbol metadata once, filter cheaply later.” The header is worth reading together with the `.cc` file because most semantic guarantees, especially lookup-map behavior and suppression rules, are implemented there.

## `sources/libabigail/src/abg-tools-utils.cc`
Purpose: large utility implementation file for tool-facing libabigail helpers: initialization, file/path inspection, debug-info detection, string/path helpers, temporary files, package/archive classification, suppression generation/loading, corpus-group assembly, kernel-distribution scanning, front-end selection, and XZ decompression.

Important symbols/configuration: `initialize`, `get_system_libdir`, `abidiff_status` bitwise operators/checkers, `timer`, filesystem helpers like `file_exists`/`is_dir`/`find_file_under_dir`, debug-info probes `file_has_dwarf_debug_info` / `file_has_ctf_debug_info` / `file_has_btf_debug_info`, string utilities, `temp_file`, `guess_file_type`, suppression builders `gen_suppr_spec_from_headers` and `gen_suppr_spec_from_kernel_abi_whitelists`, corpus-group helpers, `build_corpus_group_from_kernel_dist_under`, `create_best_elf_based_reader`, and `xz_decompressor_type::underflow`. Build-time feature flags `WITH_CTF`, `WITH_BTF`, `BAD_FTS`, and compile-time `ABIGAIL_ROOT_SYSTEM_LIBDIR` materially change behavior.

Dependencies: uses libc/POSIX APIs (`fts`, `stat`, `realpath`, `mkstemp`, `popen`, `system`), libxml2 init, liblzma, regex, ELF readers (`abg-dwarf-reader.h`, optional CTF/BTF readers), suppression/config helpers, and ABI corpus/group interfaces.

Integration role: this is glue code for CLI tools and reader setup. It decides which frontend to instantiate, discovers kernel trees and dependencies, generates suppressions from headers/whitelists, and handles compressed/container file classification before deeper ABI parsing.

Risks: several helpers shell out with unsanitized string concatenation (`rpm -qp`, `rpm -qlp`, `mkdir -p`, generic `execute_command_and_get_output`), so callers must control inputs. Some directory/file checks have edge-case bugs or surprising semantics, e.g. `dir_is_empty` treats the first `readdir` result literally and does not skip `"."` / `".."`, and `is_dir`’s symlink branch re-stats `path` rather than the resolved target. The file is broad and stateful, so behavior depends on environment variables, filesystem layout, installed tools, and build flags.

Study notes: read this by concern, not top-to-bottom. The most ABI-relevant paths are front-end selection, suppression generation/application, kernel-dist discovery, and `guess_file_type`/XZ decompression. Utility/string helpers are mostly support code.

## `sources/libabigail/src/abg-traverse.cc`
Purpose: implements the minimal state for `ir::traversable_base`, specifically whether a node is currently being visited during traversal.

Important symbols/configuration: `traversable_base::priv` with `bool visiting_`, constructor/destructor, `visiting() const`, and `visiting(bool)` setter.

Dependencies: only depends on `abg-traverse.h` and the internal pimpl pattern conventions from `abg-internal.h`.

Integration role: this is shared traversal bookkeeping for IR nodes. Traversal code can mark nodes as “in progress” to prevent recursion issues or detect cycles while walking the ABI IR graph.

Risks: no synchronization; the flag is plainly mutable state, so concurrent traversal over the same node graph would need external coordination. Semantics are intentionally narrow: `false` means both “not yet visited” and “already finished visiting”.

Study notes: this file is tiny but important conceptually. The actual traversal algorithms are elsewhere; this file just provides the per-node reentrancy marker.

## `sources/libabigail/src/abg-viz-common.cc`
Purpose: provides shared visualization constants and helpers for SVG/DOT-style output, including canvas presets, typography/style defaults, and enum-to-string conversion.

Important symbols/configuration: `ansi_letter_canvas`, `iso_a4_canvas`, typography presets `arial_typo`, `source_code_pro_typo`, `roboto_typo`, row styles like `primary_row_sty`, `base_row_sty`, `member_row_sty`, `implementation_row_sty`, plus `string_replace`, `units_to_string`, `color_to_string`, `typography::anchor_to_string`, and `typography::to_attribute`.

Dependencies: depends on visualization type declarations from `abg-viz-svg.h` and uses exceptions for unsupported enum values.

Integration role: acts as common formatting infrastructure used by the concrete SVG and DOT emitters. String-template replacement is the main rendering primitive.

Risks: rendering relies on naive string substitution, so placeholder collisions in templates would be fragile. Unknown enum values throw `std::logic_error`, making invalid style/unit state fatal rather than recoverable.

Study notes: the file is mostly constant definitions and formatting helpers. It is best read as the shared palette/layout vocabulary for the visualization backend.

## `sources/libabigail/src/abg-viz-dot.cc`
Purpose: implements Graphviz DOT emission for visualization nodes and edges.

Important symbols/configuration: `parent_sty`, `child_sty`, static `node_base::_M_count_total`, and methods `dot::write`, `start_element`, `finish_element`, `add_title`, `add_node`, `add_edge`, `add_parent`, `add_child_to_node`. Output is written to `<title>.gv` with hard-coded node/edge defaults using `FreeSans` and record-shaped nodes.

Dependencies: uses the common `string_replace` helper and visualization model types from `abg-viz-dot.h` / shared headers.

Integration role: this is one concrete serializer for whatever node hierarchy the visualization API builds. It translates internal node geometry/id fields (`_M_count`, `_M_id`, `_M_x_space`, `_M_y_space`) into DOT syntax.

Risks: output filename is derived directly from `_M_title`; invalid or hostile titles could create bad paths. The `try/catch` rethrows by value with `throw e;`, which slices derived exceptions. Styling/layout is mostly hard-coded and may be difficult to tune without editing source.

Study notes: the file is straightforward template-style emission code. Focus on how `node_base` fields map to DOT labels and dimensions, and note that deduplication is not handled in `add_child_to_node`.

## `sources/libabigail/src/abg-viz-svg.cc`
Purpose: implements SVG emission for tabular ABI/layout visualization.

Important symbols/configuration: `svg::write`, `start_element`, `finish_element`, `add_title`, `add_y_label`, `add_y_lines`, and `add_y_row`. It uses `_M_canvas`, `_M_title`, `_M_typo`, origin/spacing members, and `row` fields like `_M_offset`, `_M_size`, `_M_align`, `_M_id`, `_M_style`.

Dependencies: depends on shared helpers from `abg-viz-common.cc` (`string_replace`, `units_to_string`, `color_to_string`, typography formatting) and types declared in `abg-viz-svg.h`.

Integration role: this is the visual backend that turns layout rows into explicit SVG XML with guides, labels, rectangles, and text. It complements the DOT backend but targets precise canvas output instead of graph layout.

Risks: like the DOT writer, filename comes from `_M_title`, and exceptions are rethrown with `throw e;` slicing type information. Rendering is string-template based with fixed coordinates and no escaping visible here, so unexpected row IDs/titles may break XML if upstream data is not sanitized elsewhere.

Study notes: the row-rendering path is the main logic. Read `add_y_row` to understand the visual model: three numeric columns (`offset`, `size`, `align`) plus a label column, with style-driven background/text colors.

## `sources/libabigail/src/abg-workers.cc`
Purpose: implements a pthread-based worker-thread pool and task queue in `abigail::workers`.

Important symbols/configuration: `get_number_of_threads`, internal `worker`, `queue::priv`, `schedule_task`, `schedule_tasks`, `do_bring_workers_down`, `wait_for_workers_to_complete`, `get_completed_tasks`, and `worker::wait_to_execute_a_task`. The queue owns `tasks_todo`, `tasks_done`, worker threads, notifier callback, and shutdown state `bring_workers_down`.

Dependencies: uses POSIX threads/conds/mutexes directly, STL queue/vector, and forward declarations from `abg-workers.h` for `task_sptr` and notifier types.

Integration role: provides parallel execution infrastructure for libabigail workloads that can be decomposed into `task::perform()` units. Completion notification is serialized under `tasks_done_mutex`, giving ordered callback execution relative to other notifications.

Risks: thread-safety is mixed. `queue::get_size()` reads `tasks_todo.size()` without locking, and `get_completed_tasks()` returns a mutable reference to internal state with no synchronization guarantees. Shutdown sequencing waits for `tasks_todo` to empty, not for all currently running tasks to finish, then relies on joins after broadcasting; that appears intentional but is subtle. `bring_workers_down` is non-atomic and manually guarded, so correctness depends on the existing lock discipline.

Study notes: the core loop is simple: wait on `tasks_todo_cond`, pop FIFO work, `perform()`, append to `tasks_done`, notify, optionally exit if shutdown requested. The main thing to verify when using it is caller-side synchronization around queue inspection and task object lifetime.
