# Research: sources/binutils-gdb/libiberty/pex-one.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/pex-one.c`
- Purpose: tiny convenience wrapper to execute a single program, wait for it, and free the `pex` object.
- Important symbols/configuration: `pex_one`; it uses `pex_init`, `pex_run`, `pex_get_status`, and `pex_free`.
- Dependencies: `config.h`, `libiberty.h`, and whichever platform-specific `pex_init` is linked.
- Integration role: simple front door for callers that do not need multi-stage pipelines or manual status collection.
- Risks: `pex_init` is called with `0` rather than forwarding `flags`, so only `pex_run` receives execution flags; that is fine for run-time flags like `PEX_SEARCH`/`PEX_LAST`, but anything intended to affect object initialization would not propagate. On `pex_get_status` failure it sets `*err = 0`, losing root-cause errno.
- Study notes: this wrapper always allocates and tears down a full `pex_obj`, so it favors API simplicity over minimal overhead.
