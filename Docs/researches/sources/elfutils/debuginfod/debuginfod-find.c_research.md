# Research: sources/elfutils/debuginfod/debuginfod-find.c

Source group: `group-004706-4fdd576b5741`
Grouped report: `Docs/researches/groups/group-004706-4fdd576b5741_research.md`

## `sources/elfutils/debuginfod/debuginfod-find.c`

Purpose: command-line frontend for the library above. It parses subcommands, optionally extracts a GNU build-id from an ELF path, dispatches to `debuginfod_find_*`, prints either the cached file path or pretty JSON metadata, and supports cancellation/progress reporting.

Important symbols/configuration:
- `main`: orchestrates client creation, signal setup, `argp` parsing, build-id-or-path resolution, command dispatch, and result printing.
- `progressfn`: CLI-specific progress callback; aborts on SIGINT and either delegates to `debuginfod_default_progressfn` or emits throttled `"Progress a / b"` lines.
- `handle_sigint`: flips `interrupted` so in-flight library calls can stop cleanly through the progress callback.
- `parse_opt` / `argp`: only supported option is `-v`; on `verbose > 1` it enables library verbose fd logging.
- Supported verbs are encoded directly in dispatch logic and mirrored in `args_doc`: `debuginfo`, `executable`, `source`, `section`, `metadata`.

Dependencies:
- Public client API from `debuginfod.h`.
- ELF build-id extraction via `libdwelf`/`gelf` (`dwelf_elf_begin`, `dwelf_elf_gnu_build_id`).
- CLI parsing via `argp`.
- Optional metadata pretty-printing via `json-c` unless built in `DUMMY_LIBDEBUGINFOD` mode.

Integration role:
- Thin executable wrapper over the library; it does not implement fetching itself.
- It validates command shapes the library expects, especially absolute paths for `source` and required section/key/value arguments.
- It exercises library extras beyond raw fetch: user data setter, header/url inspection under verbosity, and JSON-file-to-stdout rendering for metadata responses.

Risks:
- Build-id parsing only treats lowercase hex as hex input; uppercase hex strings are treated as file paths.
- The program ends the `debuginfod_client` before printing `cache_name`, which is fine because the path is separately allocated, but header/url reporting must happen before `debuginfod_end`.
- Metadata output trusts the cached file to contain valid JSON; if the cache is corrupted, the CLI errors after a nominally successful fetch.
- `-v` semantics are slightly layered: one `-v` affects CLI progress/header reporting, `-vv` additionally enables library verbose tracing to stderr.

Study notes:
- The control flow is simple: parse args -> maybe derive build-id from ELF -> call one library function -> optionally pretty-print metadata -> print cached path.
- The main behavioral differences between verbs live in argument validation and output mode, not transport logic.
- For understanding cancellation, read `handle_sigint` + `progressfn` together with the library’s `progressfn_cancel` checks.
- For tests or scripted use, note that success returns the cache path on stdout for file queries, but pretty JSON for metadata queries.
