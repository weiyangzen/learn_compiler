# Research: sources/binutils-gdb/etc/update-copyright.py

Source group: `group-000170-3dd9ee4e9060`
Grouped report: `Docs/researches/groups/group-000170-3dd9ee4e9060_research.md`

## `sources/binutils-gdb/etc/update-copyright.py`
Repository-wide maintenance script that normalizes copyright notices and optionally bumps them to the current year. It targets vetted directories by default, skips generated/imported files, understands FSF and known external holders, and can optionally `quilt add` files before rewriting.

Important symbols/configuration:
- `Errors` accumulates diagnostics and controls final exit status.
- `GenericFilter` centralizes skip rules for filenames, extensions, directories, generated `.in`/`configure` files, fossilized files, and per-line filtering.
- `Copyright` holds the main regexes and rewrite logic:
  - `copyright_re` matches notice intro, years, optional `by`, and holder.
  - `other_copyright_re` flags suspicious unmatched lines.
  - `canonicalise_years`, `update_copyright`, `process_file`, `process_tree` implement normalization.
- `CmdLine` handles options `--help`, `--quilt`, `--this-year` and dispatches directories.
- Binutils-specific subclasses:
  - `ConfigFilter`, `BinutilsFilter`, `LdFilter` refine skip behavior.
  - `BinutilsCopyright` defines accepted FSF variants and external authors.
  - `BinutilsCmdLine` registers known repo directories and defaults.

Dependencies/integration:
- Uses standard Python libraries: `os`, `re`, `sys`, `time`, `subprocess`.
- Integrates as a repo-maintenance tool, not build-time code.
- Explicitly skips generated Autoconf/Automake artifacts when source inputs exist, which matters for this subset (`configure`, `Makefile.in`).

Risks:
- Rewrite safety depends on regex coverage; unusual notice formats can be flagged as errors or rewritten incorrectly.
- `guess_encoding` only tries `utf8` and `iso8859`; other encodings are unsupported.
- File rewrite happens only if no errors have been recorded globally, so one bad file can suppress writes elsewhere in the run.
- Multi-line copyright stitching uses heuristic continuation matching; malformed adjacent text could be consumed accidentally.

Study notes:
- The script distinguishes package-owned holders from external ones; only owned notices are canonicalized.
- Printed version strings in quotes get special year handling when `--this-year` is active.
- The visible skip logic explains why generated files like `configure` and `Makefile.in` should usually not be edited directly.
