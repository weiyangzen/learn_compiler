# Research: sources/binutils-gdb/gdb/event-top.c

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/event-top.c`
Purpose: top-level CLI/event-loop glue for GDB. It connects readline or non-readline stdin handling, prompt display, command assembly/execution, async signal delivery, quit handling, and interruptible `select` behavior.

Important symbols/configuration: `set_editing_cmd_var`, `exec_done_display_p`, `call_stdin_event_handler_again_p`, `bt_on_fatal_signal`, `after_char_processing_hook`, async signal tokens (`sigint_token`, `async_sigterm_token`, etc.), `callback_handler_installed`, and `sync_quit_force_run`. The readline path is wrapped by `gdb_rl_callback_read_char_wrapper_*` and `gdb_rl_callback_handler` to catch GDB exceptions safely across non-EH-aware readline code via SJLJ. Prompt/state flow is driven by `display_gdb_prompt`, `top_level_prompt`, `async_disable_stdin`, `async_enable_stdin`, and `command_line_handler`.

Dependencies/integration: heavily depends on `ui`, `top`, `interps`, `observable`, `terminal`, `inferior`, `target`, `async-event`, `ser-event`, and readline. It notifies `before_prompt` observers, which lets extension languages alter prompts, and relies on the extension-layer quit flag APIs through `set_quit_flag`/`check_quit_flag`. `interruptible_select` integrates the quit serial event so SIGINT-like wakeups can interrupt blocking waits without races.

Risks: this file mixes signal handlers, longjmp/SJLJ exception paths, readline internals, thread-local SIGSEGV dispatch, and UI state machines; regressions here can corrupt prompts, lose input, or deadlock/ignore interrupts. There is explicit version-sensitive readline handling (`RL_VERSION_MAJOR >= 7`) and sanitizer-specific behavior in `interruptible_select`, so portability bugs are a real concern.

Study notes: follow the control path `gdb_setup_readline` -> `ui->call_readline` -> `command_line_handler` -> `handle_line_of_input` -> `command_handler`. Separately trace signal flow `handle_sigint`/`handle_sigterm` -> async token -> `async_request_quit`/`async_sigterm_handler`, and note how prompt state (`PROMPT_*`) gates stdin registration and prompt rendering.
