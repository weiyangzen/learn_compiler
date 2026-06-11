# Research: sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in/chunk-360bbb26a72a-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in/chunk-360bbb26a72a-00002-of-00003_research.md` |
| 3 | 524288-645483 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in/chunk-360bbb26a72a-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-360bbb26a72a-00001-of-00003`

## `sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in` (partial chunk)

**Purpose**
- Perl driver for `gprofng display html`: it validates inputs, runs `gprofng-display-text`, parses experiment artifacts, and emits a multi-page HTML report for `.er` experiments.
- This chunk contains the top-level orchestration in `main`, global configuration/state, experiment/archive/ELF probing, metric parsing helpers, caller-callee/disassembly HTML generation, and many utility routines.

**Important symbols and configuration**
- Global booleans/state: `$TRUE`, `$FALSE`, `$g_total_function_count`, `$g_max_length_first_metric`, `$g_path_to_tools`, `$g_addressing_mode`, `%g_mapped_cmds`, warning/error buffers and counters.
- Tool/version identity: `$GP_DISPLAY_TEXT = "gprofng-display-text"`, `$driver_cmd = "gprofng display html"`, `$tool_name = "gprofng-display-html"`, `$binutils_version = "2.43.0"`.
- User options table `%g_user_settings` defines supported CLI flags, types, defaults, and whether they were explicitly set. Notable options: `-o`, `-O`, `-ct`, `-fl`, `-tp`, `-hp`, `-dm`, `-im`.
- Platform/locale config: `%local_system_config`, `%g_arch_specific_settings`, `%g_locale_settings`.
- HTML config: `%g_html_color_scheme`, `%g_html_base_file_name`, `$g_html_new_line`.
- Regexes are centralized into globals for disassembly parsing, function-call extraction, branch detection, and whitespace cleanup.

**Dependencies visible in this chunk**
- Perl modules: `bigint`, `List::Util`, `Cwd`, `File::Basename`, `File::stat`, `POSIX`, `Getopt::Long`, `feature state`.
- External commands verified/mapped at runtime: `rm`, `cat`, `hostname`, `locale`, `which`, `printenv`, `uname`, `readelf`, `mkdir`.
- Required experiment files/directories: `*.er`, `log.xml`, `map.xml`, and optional `archives/`.
- Critical sibling tool: `gprofng-display-text`, discovered either next to the script or via `PATH`.

**Integration role**
- `main` is the pipeline coordinator:
  1. Parse/validate CLI and experiment list.
  2. Verify needed OS tools.
  3. Create or clean output directory.
  4. Collect experiment metadata and base virtual addresses from `map.xml`.
  5. Determine locale, OS/arch support, and archive/ELF availability.
  6. Run `gprofng-display-text` to collect metrics and function summaries.
  7. Build per-function structures, process disassembly/source/caller-callee/calltree data, and emit HTML pages including `index.html`.
- The script uses global metadata in `%g_exp_dir_meta_data` to connect experiment directories, executable info, archive contents, and virtual address calculations across later phases.

**Key routines in this chunk**
- `main`: central workflow; most later helpers are called from here.
- `check_and_define_cmds`, `execute_system_cmd`: shell-command discovery/execution layer.
- `check_the_experiment_list`, `check_validity_exp_dirs`, `determine_base_virtual_address`, `extract_info_from_map_xml`: experiment validation and executable/base-address derivation.
- `check_loadobjects_are_elf`, `elf_phdr`, `elf_phdr_usual`, `elf_phdr_sometimes`: determine ELF/load-object address info, partly using `readelf`.
- `determine_decimal_separator`: locale-sensitive metric parsing setup.
- `check_and_proc_dis_branches`, `check_and_proc_dis_func_call`, `calculate_target_hex_address`: decode control-flow targets from disassembly text.
- `function_info`, `generate_caller_callee`, `generate_dis_html`: transform text reports into structured data and HTML.

**Notable implementation details**
- XML is parsed with regexes against line-oriented `map.xml`/`log.xml`, not an XML parser.
- ELF detection is minimal: first 4 bytes checked against `7f454c46`.
- Branch target math uses `bigint` and manual two’s-complement handling for 64-bit offsets.
- HTML generation is hand-built strings using old-style HTML (`DOCTYPE html 3.2`, `<font>` tags, inline `bgcolor`).
- Disassembly/source HTML links are created with anchors for source lines and branch targets; hot lines are background-highlighted based on metric maxima and `--highlight-percentage`.

**Risks and weaknesses visible here**
- Heavy global mutable state makes control flow and correctness hard to reason about.
- Shell execution uses interpolated strings and `qx(...)`; paths/options with spaces or shell metacharacters are risky.
- `define_the_output_directory` can `rm -rf` an output directory.
- Many comments indicate unfinished or intentionally bypassed behavior: `TBD`, `HACK`, `FAKE`, disabled rc-file processing, forced ELF assumptions.
- Architecture support is narrow in visible code: `check_support_for_processor` only accepts `x86_64`; several branch/endbr paths are x86-specific.
- Parsing is fragile:
  - regex-based XML parsing,
  - locale-sensitive number parsing,
  - manual column slicing in text reports,
  - assumptions about `readelf -l` output layouts.
- HTML escaping is incomplete in visible code: source lines replace `<` with `&lt;`, but broader escaping is not obvious.
- Error handling mixes buffered warnings/errors with immediate `die`/abort behavior, so failure modes are inconsistent.

**Study notes**
- Treat this file as the top-level report generator and state hub; most later debugging will flow through `main`.
- Track `%g_exp_dir_meta_data`, `@function_info`, `%function_address_info`, `%function_view_structure`, and `%addressobjtextm`; they appear to be the main cross-phase data carriers.
- Pay attention to the experiment/archive split: when archived ELF objects are missing or unusable, the script falls back to `map.xml`-derived addresses.
- This chunk ends mid-`generate_dis_html`; later chunks likely finish HTML emission and define additional helpers used earlier.

### Chunk 2: `chunk-360bbb26a72a-00002-of-00003`

## `sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in`

Chunk scope: mid-file Perl implementation for `gp-display-html`, centered on turning `gprofng display text` machine output into HTML pages, plus CLI parsing, logging, and experiment/function metadata extraction.

**Purpose**
- Builds report artifacts such as function overview pages, caller/callee and calltree pages, experiment summary pages, warnings pages, per-function source/disassembly HTML, and the main `index.html`.
- Drives the external `$GP_DISPLAY_TEXT` tool by writing script files (`gp-script-PC`, `gp-fsummary.script`, `gp-info-exp.script`, etc.), executing them, then parsing the generated text files.
- Normalizes function identity across views, especially duplicate routine names, by combining routine name, load object, and PC address into `alt_name`/`tag_id` metadata.

**Important symbols and configuration**
- Global state is central:
  - `%g_user_settings` controls options like `func_limit`, `calltree`, `quiet`, `verbose`, `debug`, `highlight_percentage`.
  - `%g_html_base_file_name`, `%g_html_color_scheme`, `$g_html_credits_line`, `$g_html_new_line` drive HTML naming and styling.
  - `%g_locale_settings` provides `LANG`, decimal separator conversion, and locale-sensitive parsing.
  - `%g_function_occurrences`, `%g_multi_count_function`, `%g_map_function_to_index`, `%g_function_tag_id` track duplicate-name resolution.
  - `@g_warning_msgs`, `@g_error_msgs`, counters like `$g_total_error_count` and `$g_total_warning_count` back buffered diagnostics.
- High-value routines in this chunk:
  - `generate_function_level_info`: emits `gp-display-text` scripts for function lists, metrics, caller/callee, optional calltree, and full-function metric dumps.
  - `get_function_info`: parses `fsummary` output into the main `@function_info` structure and attaches hyperlinks/alternate names.
  - `generate_function_view` + `process_function_overview`: build the function overview HTML pages per sort metric.
  - `generate_html_function_blocks`: renders caller/callee-style function blocks with hyperlinks back into source/disassembly/caller-callee views.
  - `process_function_files`: selects “hot” functions, generates source/disassembly requests, adjusts addresses via load-object base VA, and launches the listings extraction pass.
  - `parse_and_check_user_options`: two-phase CLI parsing with special handling for `--help`, `--version`, quiet/debug/verbose, output directory, and highlight percentage.
  - `gp_message`: unified logging/error/abort path; `assertion` and `abort` terminate immediately.
- Output naming conventions are hardcoded and important to follow: `functions.sort.func-PC2`, `gp-metrics-<metric>-PC`, `file.<n>.src.txt`, `file.<n>.<disassembly-base>`, `metrics-all`, `hdrinfo`, etc.

**Dependencies and integration role**
- Depends heavily on external `gprofng display text` machine-readable output format. Regexes assume exact phrases like `Current metrics:`, `PC Address:`, `Experiment started`, `User CPU:`, and header layout containing `Name` and `Excl.`.
- Uses Perl runtime features and modules visible from calls:
  - `fileparse`, `stat`, `qx(...)`, `Getopt::Long`, `List::Util::max`, `bigint::hex`.
- Calls many helpers not defined in this chunk but clearly required for integration:
  - HTML helpers like `create_html_header`, `terminate_html_document`, `create_html_credits`, `generate_a_header`.
  - execution/parsing helpers like `execute_system_cmd`, `check_the_experiment_list`, `extract_option_value`, `split_function_data_line`, `find_keyword_in_string`, `retrieve_metric_description`, `determine_base_va_address`, `function_info`, `process_source`, `generate_dis_html`.
- Integration flow visible here is:
  1. parse options and experiment list,
  2. query metrics / function summaries / experiment metadata via script files,
  3. parse those into global structures,
  4. emit HTML overview pages,
  5. request source/disassembly listings for selected functions,
  6. postprocess those listings into final per-function pages.

**Risks**
- Regex brittleness: most parsing assumes stable column layout and message wording from `gprofng`; format drift will break parsing silently or trigger `assertion`.
- Heavy mutable global state makes ordering significant and cross-function coupling high.
- Duplicate-function handling is fragile:
  - several places compare routine + address using slightly different normalizations,
  - there is an explicit `TBD HACK` around `g_function_tag_id`,
  - `alt_name` construction depends on load object basename plus address suffix.
- Shell command construction is string-based and often unquoted; experiment paths or filenames with spaces/shell metacharacters look risky.
- HTML escaping is partial: `<` is escaped in some function names, but general HTML escaping is not systematic.
- Error policy is abrupt: `gp_message("assertion"| "abort", ...)` exits immediately, which simplifies failure handling but makes recovery poor.
- `process_calltree` is essentially a stub in this chunk; calltree generation exists upstream, but HTML rendering is incomplete here.
- Some routines carry technical debt comments (`TBD`, “temporarily disabled”, “legacy”), especially around metrics/header preprocessing and duplicated work.

**Study notes**
- `@function_info` is the core data model. Each entry accumulates raw summary fields plus derived HTML links, `alt_name`, `tag_id`, `function length`, address forms, and later source/disassembly associations.
- Address handling uses multiple representations:
  - original `segment:0x...`,
  - stripped `0x...`,
  - decimal `addressobj`,
  - rebased runtime address after `determine_base_va_address`.
  Keeping those straight is necessary to follow duplicate resolution and disassembly lookup.
- The function overview renderer splits responsibility:
  - `process_function_overview` parses metric tables and aligns headers/metric columns,
  - `generate_function_view` wraps that structure into full HTML pages.
- `name_regex` and `preprocess_function_files` look like compatibility/postprocessing machinery for metric headers and may be candidates for cleanup if studying refactoring opportunities.
- Logging tiers are encoded as `debug`, `debugM`, `debugXL`, etc.; `gp_message` downgrades them through `%g_debug_size`, so tracing execution depends on both `-d` and the selected verbosity size.

### Chunk 3: `chunk-360bbb26a72a-00003-of-00003`

## `sources/binutils-gdb/gprofng/gp-display-html/gp-display-html.in`

Partial chunk covers the Perl-side core of `gp-display-html`: metric discovery, source-listing HTML generation, RC/config parsing, option normalization, output-directory setup, and several small normalization/helpers. The visible code sits in the middle/lower orchestration layer: it translates gprofng text outputs into internal hashes/strings, then emits annotated HTML with anchors, coloring, and per-function highlighting.

- **Purpose**
  - `process_metrics_data` parses two profiler text files: one with total metric values and one with the metric catalog, then builds `%metric_value`, `%metric_description`, `%metric_found`, plus summary/detail/call metric selector strings.
  - `process_source`, `process_non_target_source`, and `process_target_source` transform source listings into HTML, add anchors per source line/function, and color hot or near-hot lines based on collected metric maxima.
  - `process_rc_file`, `process_user_options`, `wrap_up_user_options`, `verify_if_input_is_valid`, and `set_up_output_directory` form the user/config ingestion path.
  - Helpers such as `retrieve_metric_description`, `tag_name`, `set_debug_size`, `set_default_metrics`, `set_system_specific_variables`, `set_title`, and `verify_consistency_experiments` normalize data for later rendering/navigation.

- **Important symbols / configuration**
  - Global state drives nearly everything: `%g_user_settings`, `%g_locale_settings`, `%g_html_color_scheme`, `%g_arch_specific_settings`, `%g_mapped_cmds`, `%g_function_tag_id`, `%g_tagged_names`, `%g_exp_dir_meta_data`, and counters like `$g_total_error_count`.
  - Metric parsing is regex-heavy. Key patterns include:
    - totals file: `Exclusive*` / `Inclusive*` filtering in `process_metrics_data`
    - metric catalog decoding via `extract_metric_specifics`
    - source listing line formats built dynamically from `$number_of_metrics` and locale decimal separator
  - Highlighting behavior is controlled by `highlight_percentage` and `threshold_percentage`.
  - Config-file values are typed by `g_user_settings->{keyword}->{data_type,no_of_arguments,current_value,defined}` and validated through `verify_if_input_is_valid`.

- **Dependencies visible in this chunk**
  - Internal helper dependencies not defined here: `gp_message`, `extract_metric_specifics`, `extract_source_line_number`, `color_string`, `check_metric_values`, `create_html_header`, `generate_home_link`, `terminate_html_document`, `html_text_empty_file`, `get_basename`, `is_file_empty`, `execute_system_cmd`, `print_table_user_settings`, and `max`.
  - Standard/ambient Perl dependencies include `Cwd::abs_path`, bareword filehandles, regex captures, and `state` in `tag_name`.
  - Integration assumes upstream text producers emit stable formats for totals, metric catalogs, source listings, and disassembly headers.

- **Integration role**
  - This code is the adapter between raw gprofng textual artifacts and the generated HTML report set.
  - `process_source` depends on `function_info` metadata to locate the target routine and link source/disassembly views consistently through function tags and line anchors.
  - `set_default_metrics` and `process_metrics_data` define the metric selector strings later used by downstream report generation.
  - `set_system_specific_variables` / `set_arch_and_regexes` prepare architecture-specific disassembly parsing state, though only x86_64 is clearly supported in this chunk.

- **Risks / code smells**
  - `process_rc_file` uses string comparisons for counts (`ge`, `eq`) instead of numeric (`>=`, `==`); this can mis-handle field counts such as `10`.
  - The same routine splits config lines with `split(/\s/, ...)`, which can create empty fields on repeated whitespace; `split(/\s+/, ...)` would be safer.
  - `verify_if_input_is_valid` accepts empty strings for several types (`pinteger`, `integer`, `metric_names`, `path`) because the regexes use `*`.
  - `split_function_data_line` appears to have a likely bug: `$find_metrics_2_regex` is reassigned instead of appended, so the intended regex is probably broken.
  - HTML escaping only replaces `<`; raw `&`/`>` in source text can still produce malformed or misleading HTML.
  - `set_up_output_directory` shells out to `rm -rf` / `mkdir -p` using concatenated strings; safety relies on prior validation and only explicitly guards against literal `"*"`.
  - `process_user_options` returns `$outputdir` without setting it in this function, suggesting either deferred initialization or a stale return slot.
  - `rnumerically` and `set_arch_and_regexes` look legacy/underused; comments already mark some paths as TBD or removable.
  - Many branches log assertions for format drift rather than recovering; input format changes in gprofng output will likely break report generation.

- **Study notes**
  - Start by tracing the data flow: `process_rc_file` / CLI settings -> `process_user_options` -> metric setup (`set_default_metrics` or `process_metrics_data`) -> `process_source`.
  - The most important internal contracts are the metric spec normalization (`e.%foo` -> stored/compared forms) and the source-line regexes built from `$number_of_metrics`.
  - If modifying this file, test with multiple locales, repeated whitespace in RC files, empty source/disassembly files, and metric lists containing ignored/default entries.
  - The chunk contains several explicit compatibility shims and TODOs; treat the current text formats as ABI-like inputs for this script.
