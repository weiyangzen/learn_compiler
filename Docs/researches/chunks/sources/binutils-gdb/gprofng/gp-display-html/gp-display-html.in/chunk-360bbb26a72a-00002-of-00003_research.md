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
