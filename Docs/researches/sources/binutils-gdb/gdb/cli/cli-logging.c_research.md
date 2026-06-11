# Research: sources/binutils-gdb/gdb/cli/cli-logging.c

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli/cli-logging.c`
- Purpose: implements `set/show logging ...` commands and the `logging_file` wrapper that duplicates or redirects GDB output and debug output to a logfile.
- Important symbols/config: `logging_filename`, `logging_overwrite`, `logging_redirect`, `debug_redirect`, `logging_enabled`, `saved_filename`, `log_file`, `logging_redirect_for_file`, `debug_redirect_for_file`, `handle_redirections`, `set_logging_on/off`, and `logging_file<T>::ordinary_output`.
- Dependencies: CLI command registration, `logging-file.h` template wrapper, `ui_file` abstraction, styled filename output, and standard file-backed `ui_file` implementations.
- Integration role: sits beneath normal output streams so the rest of GDB can write to `gdb_stdout`/debug streams without caring whether output is being copied to or redirected into a logfile.
- Risks: configuration changes while logging is active do not take effect until logging is cycled off/on, by design; state is global and singleton-like; redirect semantics distinguish ordinary and debug output, so mixed-output behavior depends on both redirect flags.
- Study notes: the separation between user-configured flags and `*_for_file` applied flags is deliberate compatibility behavior. Deprecated aliases `set logging on/off` are now wrappers around `set logging enabled on/off` with default args and deprecation metadata.
