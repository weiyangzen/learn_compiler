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
