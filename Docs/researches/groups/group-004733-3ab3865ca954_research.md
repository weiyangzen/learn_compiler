## `sources/libabigail/include/abg-reporter.h`
Purpose: declares the reporting interface for libabigail’s diff engine. It separates diff computation from presentation, with polymorphic reporters emitting human-readable output to `std::ostream`.

Important symbols/configuration:
- `comparison::reporter_base` is the abstract API. It has `diff_to_be_reported`, `diff_has_net_changes`, and a large overload set of `report(...)` methods for each diff node type.
- `default_reporter` is the main concrete reporter. It adds helper routines for typedef, qualified type, reference, pointer-to-member, and function-type local-change reporting.
- `leaf_reporter` specializes `default_reporter` to emit only leaf changes, overriding filtering and several `report(...)` methods.
- Typedefs `reporter_base_sptr` and `default_reporter_sptr` standardize shared ownership.

Dependencies:
- Depends only on forward declarations of diff types and STL I/O/string/memory in this header.
- Concrete behavior depends on the diff hierarchy elsewhere in `comparison`.

Integration role:
- This is the output boundary for ABI diff results. Tools like `abidiff` likely choose one reporter strategy and pass the diff tree through it.
- The overload-per-diff-type design implies static dispatch at the interface edge but dynamic dispatch on reporter implementation.

Risks:
- API surface is wide; adding a new diff node type requires synchronized interface updates across `reporter_base`, `default_reporter`, and `leaf_reporter`.
- No `override` keywords, so signature drift would be easier to miss in older compiler modes.
- The reporting contract is stream-oriented and side-effectful; testing likely needs golden-output comparisons.

Study notes:
- Read this together with diff node definitions and reporter implementations to understand traversal/report order.
- `diff_to_be_reported` versus `diff_has_net_changes` is the key filtering split: node-level suppression vs corpus-level “meaningful change” determination.

## `sources/libabigail/include/abg-sptr-utils.h`
Purpose: provides small utilities for wrapping C-style resources in `std::shared_ptr`.

Important symbols/configuration:
- `sptr_utils::build_sptr(T* p)` and `build_sptr()` are declared as templates intended to be specialized per wrapped C type.
- `noop_deleter` is a generic deleter that intentionally does nothing.

Dependencies:
- Includes `<regex.h>` and `<memory>`. The regex include suggests some specializations probably target POSIX regex objects elsewhere.
- Uses only `std::shared_ptr` in the interface.

Integration role:
- This header standardizes ownership adaptation for C APIs used inside libabigail.
- `noop_deleter` supports non-owning shared pointers where lifetime is managed externally.

Risks:
- Templates are only declared here, not defined generically; missing specializations will fail at link or compile time depending on usage.
- `noop_deleter` can hide lifetime bugs by making shared ownership look real when it is not.

Study notes:
- Look for explicit `build_sptr` specializations in source files to see which C resources are wrapped and with what deleters.
- Treat `noop_deleter` uses as suspicious until the external lifetime is clear.

## `sources/libabigail/include/abg-suppression.h`
Purpose: defines the suppression subsystem used to ignore selected ABI diffs, symbols, files, or types based on INI-configured rules.

Important symbols/configuration:
- `suppr::suppression_base` is the root abstraction. It stores labeling plus filename/SONAME matching properties and exposes `suppresses_diff`.
- `read_suppressions(...)` loads suppression specs from stream or file.
- `negated_suppression_base` marks inverse-match semantics; helpers `is_negated_suppression(...)` expose runtime classification.
- `type_suppression` is the richest rule type. It filters by type name/regex, type kind, reach kind, size-change flag, member names, source locations, changed enumerators, and flexible-array-member conversion strictness.
- `type_suppression::insertion_range` and its `boundary` variants model offset ranges for member insertions, including integer, function-call-expression, and named boundaries.
- `negated_type_suppression` inverts `type_suppression` logic.
- `function_suppression` filters function diffs/symbols by names, regexes, return type, parameter specs, symbol version, aliases, and `change_kind` bitmask.
- `variable_suppression` does the same for variables, with its own `change_kind`.
- `file_suppression` is for excluding files from loading, not just suppressing reported diffs.
- Free functions such as `suppression_matches_*`, `is_*_suppressed`, and `suppression_can_match` tie rules to frontend state (`fe_iface`).

Dependencies:
- Directly depends on `abg-ini.h` and `abg-ir.h`.
- Uses IR types such as `type_base_sptr`, `function_decl`, `var_decl`, `scope_decl`, `elf_symbol`, `class_or_union`, `location`, and diff context.
- Uses POSIX-style regex wrappers via `regex::regex_t_sptr` and parsed INI expressions via `ini::function_call_expr_sptr`.

Integration role:
- Central policy layer between frontend-loaded ABI artifacts and reporting/comparison.
- Supports both report-time suppression (`suppresses_diff`) and load-time pruning (`file_suppression`, `get_drops_artifact_from_ir`).
- The API suggests suppressions are reused across multiple tools and readers via `fe_iface`.

Risks:
- This is a high-complexity API with many orthogonal filters and multiple ownership-bearing `priv_` PIMPLs.
- Multiple inheritance in `negated_type_suppression` complicates reasoning about semantics and destruction.
- Bitmask enums use plain enums, not scoped enums; operator misuse is easier.
- Several setters/getters expose mutable containers directly, so invariants may rely on implementation-side validation.
- Matching behavior is regex-heavy and likely performance-sensitive on large corpora.

Study notes:
- This header is a core “policy language” for libabigail. Start by mapping the lifecycle: parse INI -> build suppression objects -> frontend matching -> diff/report filtering.
- The `insertion_range` machinery is ABI-layout-specific and worth studying with corresponding implementation/tests.
- Distinguish “match by name” from “match by symbol” and “match by type/location”; the API keeps these concerns separate.

## `sources/libabigail/include/abg-tools-utils.h`
Purpose: declares shared utility functions and helper types used by libabigail command-line tools and ELF/corpus handling code.

Important symbols/configuration:
- Filesystem/process helpers: `file_exists`, `is_regular_file`, `dir_exists`, `ensure_dir_path_created`, `real_path`, `execute_command_and_get_output`, `find_file_under_dir[s]`, etc.
- Debug-info detection: `file_has_dwarf_debug_info`, `file_has_ctf_debug_info`, `file_has_btf_debug_info`.
- String helpers: prefix/suffix checks, ASCII checks, splitting, trimming, whitespace normalization.
- Suppression generators/loaders: `gen_suppr_spec_from_headers`, `gen_suppr_spec_from_kernel_abi_whitelists`, `load_default_system_suppressions`, `load_default_user_suppressions`.
- Kernel/package helpers: kernel dist path discovery, RPM/DEB naming, kernel package checks.
- Corpus/dependency assembly: `get_dependencies`, `add_binaries_into_corpus_group`, `stick_corpus_and_*_into_corpus_group`, `build_corpus_group_from_kernel_dist_under`.
- `temp_file` wraps `mkstemp` with RAII-like cleanup and stream access.
- `file_type` classifies supported inputs, including ABI XML, ELF, archive/package, directory, tar, and compressed XZ.
- `abidiff_status` is a bitmask exit-status contract used by tools like `abidiff`/`abicompat`.
- `timer` provides elapsed-time measurement and formatting.
- `create_best_elf_based_reader` selects a reader for an ELF file based on debug info and requested origin.
- `xz_decompressor_type` is a custom `std::streambuf` for xz decompression.
- `ABG_ASSERT_NOT_REACHED` aborts with source-location diagnostics.

Dependencies:
- Includes `abg-suppression.h` and `abg-elf-based-reader.h`, so this header bridges utility code with suppression and reader subsystems.
- Uses many IR/container types: `corpus`, `corpus_group`, `environment`, `fe_iface_sptr`, `elf_based_reader_sptr`.

Integration role:
- Acts as a toolbox layer for frontends and CLI tools, especially around input discovery, packaging, decompression, suppression defaults, and corpus construction.
- `abidiff_status` is part of the external behavioral contract of tools.
- `guess_file_type` and decompression support are likely the first stage in tool input pipelines.

Risks:
- Very broad responsibility surface: filesystem, packaging, kernel layouts, decompression, string munging, readers, and status handling all coexist.
- Duplicate declaration of `get_file_path_dirs_under_dir` appears twice; harmless in headers but suggests maintenance drift.
- Custom compression streambufs and temp-file handling are resource-sensitive and require careful implementation.
- Plain enum bitmasks and overloaded operators are easy to misuse if callers assume boolean semantics.

Study notes:
- This header is best read by grouping APIs: file discovery, suppression handling, corpus assembly, packaging/kernel helpers, and generic utilities.
- `file_type` and `abidiff_status` are especially important because they define tool-visible behavior.
- Follow `create_best_elf_based_reader` and corpus-group helpers into implementation to see the actual frontend selection logic.

## `sources/libabigail/include/abg-traverse.h`
Purpose: defines the minimal base abstractions for visitor-driven traversal of node hierarchies, especially IR trees.

Important symbols/configuration:
- `ir::node_visitor_base` is an empty root for visitor hierarchies.
- `ir::traversable_base` is the root for visitable node types, with internal `visiting()` state and documented expectations for derived `traverse(...)` overloads.

Dependencies:
- Includes only `abg-fwd.h`; the header is intentionally lightweight and generic.

Integration role:
- Establishes the traversal contract used by IR nodes without forcing a single concrete visitor signature into the base class.
- The commented-out virtual `traverse(node_visitor_base&)` shows the design choice: derived classes define typed visitor overloads that hide this conceptual base API.

Risks:
- The API is largely documentary in this header; correct use depends on conventions enforced elsewhere.
- Hidden overloads can make traversal APIs harder to discover and easier to misuse.
- The `visiting` state suggests re-entrancy/recursion protection, but policy is not visible here.

Study notes:
- This is a framework seam, not a complete traversal API. Read with the concrete IR visitor types and node implementations.
- The key design idea is compile-time specialization of visitor interfaces while retaining a shared “traversable” concept.

## `sources/libabigail/include/abg-version.h.in`
Purpose: build-time template for generating version macros.

Important symbols/configuration:
- Defines string macros for `ABIGAIL_VERSION_MAJOR`, `MINOR`, `REVISION`, `SUFFIX`.
- Separately defines ABI XML format version macros `ABIGAIL_ABIXML_VERSION_MAJOR` and `MINOR`.
- Uses configure-time substitution placeholders like `@VERSION_MAJOR@`.

Dependencies:
- No code dependencies; this is generated by the build/configure system.

Integration role:
- Exposes build metadata to compiled code and possibly installed consumers.
- Separates library version from ABIXML schema/versioning, which matters for compatibility and serialization.

Risks:
- Macros are strings, not integers; consumers must not assume numeric preprocessor arithmetic.
- Any mismatch between configured values and actual serialization compatibility would be externally visible.

Study notes:
- Check the build system templates/rules to see where these values come from and whether ABIXML versioning changes independently from library release versioning.

## `sources/libabigail/include/abg-viz-common.h`
Purpose: shared visualization primitives for ABI visualization backends, covering units, canvas sizes, colors, typography, and styles.

Important symbols/configuration:
- `string_replace` is a general utility likely used by renderers.
- `enum class units` plus `units_to_string` support millimeter/pixel output units.
- `canvas` describes page size; `ansi_letter_canvas` and `iso_a4_canvas` are exported presets.
- `enum class color` plus `color_to_string` define a small palette.
- `typography` encapsulates face, size, color, extra attributes, and text-anchor serialization.
- `style` bundles text color, fill color, and free-form attributes.
- Exported typography presets: `arial_typo`, `source_code_pro_typo`, `roboto_light_typo`.

Dependencies:
- Uses STL strings/streams/tuples/arrays only.

Integration role:
- Common substrate for DOT and SVG emitters; gives rendering backends shared naming and style conventions.
- The exported constants imply a library-owned default visual identity.

Risks:
- `units_type` is `unsigned short`, which may be tight for larger coordinates or scaling math.
- Style is intentionally minimal; richer outputs may end up encoding backend-specific attributes into `_M_attributes` strings.
- Font names are environment-dependent and may not be portable/render identically everywhere.

Study notes:
- This header is data-model focused. The interesting part is how the backends interpret `_M_attributes` and convert units/colors into actual markup.
- The comment about changing output via abstraction suggests the authors expect visual tuning without large caller churn.

## `sources/libabigail/include/abg-viz-dot.h`
Purpose: declares a DOT-format renderer for class inheritance-like graphs.

Important symbols/configuration:
- `node_base` models graph nodes with an `id`, serial count, parent/child type tag, spacing, and style reference.
- `parent_node` and `child_node` are thin typed wrappers using exported styles `parent_sty` and `child_sty`.
- `dot` owns a title and output buffer, and exposes methods to start/finish the graph, add title/nodes/edges, and write output.

Dependencies:
- Includes `abg-viz-common.h` for `style`, `units_type`, and shared visualization helpers.

Integration role:
- Provides one visualization backend for ABI/IR relationships, apparently focused on inheritance graphs rather than layout.
- The internal `ostringstream` indicates buffered generation followed by explicit emission in `write()`.

Risks:
- `node_base::_M_count_total` is mutable global state; unless defined/guarded carefully, it may be non-thread-safe and may leak numbering across graphs.
- `dot::write()` has no explicit output target in the interface, so behavior depends on implementation choices not visible here.
- The API is not obviously const-correct; `empty()` is non-const.

Study notes:
- Focus on how `add_node` and `add_edge` serialize identifiers and style strings.
- The comments say “single class inheritance,” so verify whether multiple inheritance or broader graphs are actually supported in implementation.

## `sources/libabigail/include/abg-viz-svg.h`
Purpose: declares an SVG renderer for class layout / size / alignment visualization.

Important symbols/configuration:
- `row` models one rendered layout row with identifier, style, offset, size, and alignment.
- Exported row styles: `primary_row_sty`, `base_row_sty`, `member_row_sty`, `implementation_row_sty`.
- `svg` owns title, canvas, typography, coordinate/spacing state, and an output buffer.
- Methods structure the output lifecycle: `start_element`, `finish_element`, `add_title`, `add_y_row`, `add_y_lines`, `add_y_label`, `write`, with convenience `start()` and `finish()`.

Dependencies:
- Includes `abg-viz-common.h`.

Integration role:
- This is the layout-oriented visualization backend, complementary to the relationship-oriented DOT backend.
- The constructor defaults to `ansi_letter_canvas` and `arial_typo`, so callers can produce output with minimal configuration.

Risks:
- Coordinate storage also uses `units_type` (`unsigned short`), which can constrain precision or larger diagrams.
- `write()` destination is not visible here, so output side effects need inspection.
- The renderer encodes layout semantics in simple scalar fields; richer ABI layout concepts like holes/padding rely entirely on calling code discipline.

Study notes:
- The three-column `_M_x_size = 3` matches the comment: offset, size, align.
- Read implementation to see whether `_M_y_size` is derived from rows added or needs explicit maintenance.

## `sources/libabigail/include/abg-workers.h`
Purpose: declares a worker-thread / thread-pool abstraction for running independent tasks in parallel.

Important symbols/configuration:
- `workers::get_number_of_threads()` likely exposes hardware or configured worker count.
- `task` is the abstract work unit with pure virtual `perform()`.
- `task_sptr` uses shared ownership for scheduled work.
- `queue` is the thread-pool façade. It supports configurable worker count, optional completion notifier, task scheduling, waiting, and access to completed tasks.
- `queue::task_done_notify` is a callback functor invoked when a task completes.

Dependencies:
- Only STL memory/vector in the header; concurrency primitives are hidden behind `queue::priv`.

Integration role:
- Generic parallel execution support for libabigail internals, likely useful for bulk file processing or independent analyses.
- The PIMPL design hides threading implementation details from consumers.

Risks:
- `get_completed_tasks() const` returns a non-const reference, which is surprising and could expose internal mutable state unsafely.
- Shared ownership of tasks plus asynchronous completion callbacks can complicate lifetime reasoning.
- Thread-safety guarantees for notifier invocation order, task ordering, and queue reuse are not visible here.

Study notes:
- The API is intentionally small. The first implementation questions to answer are: blocking semantics of `schedule_task`, whether destruction waits, and what happens on task exceptions.
- Completion tracking is explicit, so this is more than a fire-and-forget pool.

## `sources/libabigail/include/abg-writer.h`
Purpose: declares the XML serialization entry points for libabigail IR objects and corpora.

Important symbols/configuration:
- Namespace `xml_writer`.
- `type_id_style_kind` selects how type IDs are emitted: `SEQUENCE_TYPE_ID_STYLE` or `HASH_TYPE_ID_STYLE`.
- `write_context` is the central opaque writer state; `create_write_context` builds it from an `environment` and output stream.
- Numerous `set_*` functions configure emitted details: locations, annotations, architecture, corpus path, compilation directory, ELF `NEEDED`, undefined symbols, default sizes, short locations, parameter names, and type ID style.
- `set_common_options` is a template bridge from tool option structs into a `write_context`; it assumes specific field names on `OPTS`.
- Core writers: `write_translation_unit`, `write_corpus_to_archive` overloads, `write_corpus`, `write_corpus_group`.
- Under `WITH_DEBUG_SELF_COMPARISON`, debug helpers emit canonical type IDs.

Dependencies:
- Includes `abg-fwd.h` and uses `abigail::ir` names directly via `using namespace`.
- Depends on `environment`, `translation_unit`, `corpus`, `corpus_group`, and stream/string/shared_ptr types.

Integration role:
- This is the serialization boundary for libabigail’s native XML/ABIXML output.
- `write_context` centralizes policy, so CLI tools can translate option parsing into stable output behavior.
- The archive-writing overloads suggest both direct file emission and temporary/default-path workflows.

Risks:
- `set_common_options` is duck-typed and brittle: callers must provide exactly named fields with compatible types.
- `using namespace abigail::ir;` in a public header increases namespace pollution for includers.
- Large numbers of boolean toggles can create complex output mode combinations that need regression coverage.

Study notes:
- Pair this with `abg-version.h.in`: ABIXML version macros likely matter to emitted format.
- The choice between sequence and hash type IDs is a key compatibility/stability axis for serialized output and diffability.

## `sources/libabigail/libabigail.pc.in`
Purpose: `pkg-config` template for installed `libabigail` consumers.

Important symbols/configuration:
- Substituted paths: `prefix`, `exec_prefix`, `libdir`, `includedir`.
- Package metadata: `Name`, `Description`, `Version`.
- `Requires.private: libxml-2.0 >= @LIBXML2_VERSION@` records a private dependency on libxml2.
- `Libs: -L${libdir} -labigail` and `Cflags: -I${includedir}/libabigail` define the consumer compile/link contract.

Dependencies:
- Build-time substitution via configure tooling.
- Exposes libxml2 as a private dependency rather than public compile requirement.

Integration role:
- This is the install-time integration surface for downstream builds using `pkg-config`.
- The include path implies public headers install under `libabigail/`.

Risks:
- If downstream code directly uses transitive libxml2-exposed types from public headers, `Requires.private` may be insufficient for static or unusual builds.
- Any divergence between installed headers and `Cflags` include layout will break consumers immediately.

Study notes:
- Check whether public headers expose libxml2 types directly; if they do, the `private` dependency choice deserves scrutiny.
- The file confirms libabigail’s intended external consumption model more clearly than the C++ headers do.
