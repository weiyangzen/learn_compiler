# Research: sources/binutils-gdb/gdb/extension.h

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/extension.h`
Purpose: public extension-language API. It defines extension language enums, frame-filter and breakpoint-stop enums, type-printer/xmethod abstractions, missing-file result objects, and the exported wrappers that higher-level GDB code calls.

Important symbols/configuration: `extension_language`, `ext_lang_bt_status`, `frame_filter_flags`, `ext_lang_frame_args`, `ext_lang_bp_stop`, `ext_lang_type_printers`, `ext_lang_rc`, `xmethod_worker`, `ext_lang_missing_file_result`, and the exported functions for sourcing scripts, auto-loading, pretty printing, frame filtering, xmethods, colorization, custom disassembly, missing-file lookup, and cooperative SIGINT (`check_quit_flag`, `set_quit_flag`). `scoped_disable_cooperative_sigint_handling` is the public RAII control for temporarily forcing SIGINTs into GDB’s global path.

Dependencies/integration: this is the interface consumed both by extension backends and by core subsystems like prompt handling, pretty printing, stack printing, breakpoint evaluation, and missing-debuginfo recovery.

Risks: much of the API returns tri-state status (`OK`/`NOP`/`ERROR`), so callers must preserve the “stop on first success or error” policy implemented in `extension.c`. `ext_lang_missing_file_result` encodes mutually relevant but independent outputs (`filename` and `try_again`), so misuse could lead to ambiguous recovery logic.

Study notes: start here to understand what the extension system promises; then read `extension-priv.h` for backend-facing details and `extension.c` for the actual dispatch policy.
