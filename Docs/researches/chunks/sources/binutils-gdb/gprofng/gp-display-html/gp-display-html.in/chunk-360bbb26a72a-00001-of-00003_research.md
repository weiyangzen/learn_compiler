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
