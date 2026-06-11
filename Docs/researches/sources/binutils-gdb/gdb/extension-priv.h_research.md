# Research: sources/binutils-gdb/gdb/extension-priv.h

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/extension-priv.h`
Purpose: private implementation details for GDB’s extension-language subsystem. It describes extension-language descriptors, script-loading hooks, runtime ops tables, and the state objects used for active-language and signal-handler transitions.

Important symbols/configuration: `extension_language_defn`, `extension_language_script_ops`, `extension_language_ops`, `signal_handler`, `active_ext_lang_state`, `set_active_ext_lang`, and `restore_active_ext_lang`. `extension_language_ops` is the main capability matrix: init/shutdown, embedded-script eval, pretty printers, frame filters, breakpoint conditions, cooperative SIGINT hooks, prompt hooks, colorizers, custom disassembly, and missing-debuginfo/file recovery.

Dependencies/integration: this header is consumed by `extension.c` and by specific language backends. It references CLI script control types, breakpoints, values/types, disassembly, btrace, and program spaces, showing that extension languages can reach many major GDB subsystems.

Risks: the ops table is large and mostly optional; partial implementations must follow documented all-or-nothing groups like type printers or cooperative SIGINT support. Signal-handler state here is critical because extension-language calls can temporarily replace SIGINT behavior.

Study notes: read this file as the capability contract for Python/Guile integration. The most important runtime concept is cooperative SIGINT handling via `set_quit_flag`/`check_quit_flag`.
