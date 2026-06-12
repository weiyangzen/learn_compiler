# Research: sources/gcc/gcc/c-family/c-ppoutput.cc

## Purpose

`c-ppoutput.cc` is the implementation behind C-family preprocess-only output. It consumes tokens from libcpp and reconstructs textual output with correct spacing, line markers, pragma handling, macro dumps, include tracing, and PCH-preprocess annotations across normal, directives-only, traditional, and no-output modes.

## Important APIs and Data Structures

- The file-scope `print` struct is the central mutable output state. It tracks the output stream, previous/source tokens, current emitted line/file, whether anything has been printed on the current line, current system-header state, and the active `token_streamer`.
- `macro_queue` plus `define_queue`/`undef_queue`: deferred storage for `-dU` output that must be emitted at newline boundaries.
- `preprocess_file()` and `init_pp_output()`: top-level entry points that choose scanning mode and install libcpp callbacks.
- `class token_streamer`: encapsulates token-to-text streaming, including paste avoidance, line-marker emission, pragma tracking, and special handling for `CPP_EMBED`.
- Mode-specific scanners: `scan_translation_unit`, `scan_translation_unit_directives_only`, and `scan_translation_unit_trad`.
- Line-control helpers: `maybe_print_line`, `print_line`, `do_line_change`, `pp_file_change`, and `pp_dir_change`.
- Callback suite for libcpp: `cb_define`, `cb_undef`, `cb_used_define`, `cb_used_undef`, `cb_include`, `cb_ident`, `cb_def_pragma`, and `cb_read_pch`.

## Control Flow

1. `init_pp_output` inspects global flags and registers only the callbacks needed for the chosen preprocessing mode, macro dump mode, include tracing, or PCH-preprocess support. It also initializes the `print` state.
2. `preprocess_file` selects one of four execution paths:
   - `cpp_scan_nooutput` when preprocessing must occur without textual output,
   - `scan_translation_unit_trad` for traditional mode,
   - `scan_translation_unit_directives_only` for `-fdirectives-only`,
   - `scan_translation_unit` for normal token streaming.
3. `scan_translation_unit` repeatedly fetches tokens with locations and delegates to `token_streamer::stream`, optionally passing them through `lang_hooks.preprocess_token`.
4. `token_streamer::stream` updates `input_location`, resolves whitespace and paste-avoidance rules, emits line markers when the logical location or system-header state changes, handles deferred-pragma tokens, prints or suppresses pragma bodies depending on language mode, and accounts for embedded newlines in string/comment tokens.
5. Callback paths inject side output: macro definitions/undefinitions, include traces, `#ident`, copied `#pragma` directives, and PCH replay markers.
6. At EOF, pending macro queues and trailing newlines are flushed so the emitted stream is syntactically stable.

## Dependencies

- Libcpp internals from `../libcpp/internal.h` and the C-family interface from `c-common.h` and `c-pragma.h`.
- Front-end hooks such as `lang_hooks.preprocess_token` and `lang_hooks.preprocess_undef`.
- File remapping support through `remap_macro_filename`.
- PCH restoration via `c_common_valid_pch`, `c_common_read_pch`, and `c_init_preprocess`.
- GCC line-map utilities and source-location helpers.

## Integration Points

- Serves as the backend for `-E`, macro-dump flags (`-dM`, `-dD`, `-dN`, `-dU`), include tracing, and directives-only preprocessing configured in `c-opts.cc`.
- Uses `c_pp_lookup_pragma` and `c_pp_invoke_early_pragma_handler` so deferred pragma tokens can still affect preprocessing output or state.
- Emits `#pragma GCC pch_preprocess` when replaying PCH loads, allowing downstream recompilation of preprocessed output to reattach the same PCH.
- Coordinates with `lang_hooks.preprocess_token` so language front ends can observe or modify token flow without owning the text emission logic.

## Risks

- The file reconstructs concrete source text from token streams, so spacing and line-marker bugs are easy to make and often mode-specific.
- The `print` struct is global mutable state, which makes callback ordering and reentrancy assumptions important.
- System-header transitions, raw-string newlines, and macro-expanded tokens all affect `src_line`; mishandling them produces incorrect or noisy line markers.
- Pragma emission is deliberately suppressed for assembly-language preprocessing, so extending pragma behavior must preserve that constraint.
- `cb_read_pch` notes that PCH restoration destroys frontend parser state; forgetting the `c_init_preprocess` reinitialization would break later pragma handling.

## Test/Build Signals

- There are no local selftests in this file.
- Behavior is externally visible through preprocess output for flags like `-E`, `-P`, `-d*`, `-fdirectives-only`, `-traditional-cpp`, `-H`, and `-fpch-preprocess`.
- Several control paths are guarded by explicit file/line emissions, such as `#pragma GCC pch_preprocess`, `#ident`, and line-marker flags `1`, `2`, and `3`.
- Failure modes are mostly semantic rather than fatal: incorrect output shape, misplaced markers, or missing callback side effects would show up in downstream preprocessing/build comparisons.
