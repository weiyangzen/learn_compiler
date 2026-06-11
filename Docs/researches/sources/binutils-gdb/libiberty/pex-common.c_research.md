# Research: sources/binutils-gdb/libiberty/pex-common.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/pex-common.c`
- Purpose: platform-independent core for process execution pipelines: object setup, temp-file/pipeline plumbing, status collection, output/error stream access, and cleanup.
- Important symbols/configuration: `pex_init_common`, `pex_run_in_environment`, `pex_run`, `pex_input_file`, `pex_input_pipe`, `pex_read_output`, `pex_read_err`, `pex_get_status`, `pex_get_times`, `pex_free`; internal helpers `pex_add_remove`, `temp_file`, `pex_get_status_and_time`. Behavior depends on flags such as `PEX_LAST`, `PEX_USE_PIPES`, `PEX_SUFFIX`, `PEX_STDERR_TO_PIPE`, `PEX_SAVE_TEMPS`, `PEX_RECORD_TIMES`, and binary/append flags.
- Dependencies: `libiberty.h` allocation/temp helpers (`XNEW`, `XRESIZEVEC`, `xstrdup`, `concat`, `make_temp_file`), `pex-common.h` abstractions, and per-platform `pex_funcs` methods for open/pipe/spawn/wait/close.
- Integration role: central state machine behind all `pex_*` front-ends; platform files only implement `struct pex_funcs`.
- Risks: sequencing constraints are strict. Mixing temp-file and pipe modes incorrectly yields `EINVAL`-style failures. Cleanup paths must avoid descriptor leaks and double-closes. `pex_free` waits on forgotten children, which is useful but can block unexpectedly.
- Study notes: temp-file pipelines force synchronization before downstream stages open the file. Ownership of generated temp names is carefully tracked via `next_input_name_allocated` and `remove[]`.
