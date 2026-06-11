## `sources/libabigail/tools/kmidiff.cc`
Purpose: CLI entry point for `kmidiff`, a kernel module interface diff tool built on libabigail. It parses user options, constructs two kernel `corpus_group` inputs from either kernel distribution directories or ABI XML corpus-group files, computes a diff, reports it, and returns an `abidiff_status` bitmask.

Important symbols/configuration:
- `struct options` holds all CLI state, including output toggles, suppression/whitelist paths, debug-info roots, `vmlinux` overrides, and optional exported-interface filtering.
- `parse_command_line(...)` implements ad hoc option parsing. Notable behavior: `--version`/`--help` short-circuit early; `--debug-info-dir*` paths are normalized with `make_path_absolute`; `--exported-interfaces-only` and `--allow-non-exported-interfaces` write an `optional<bool>`.
- `set_diff_context(...)` configures reporting and filtering on `diff_context`, including harmless-category suppression, leaf-only output, impacted interface display, and numeric formatting.
- `requested_fe_kind` selects the corpus front end: DWARF by default, optionally CTF/BTF behind `WITH_CTF`/`WITH_BTF`.
- `main(...)` drives validation, environment setup, corpus-group loading, diff computation, reporting, and exit status encoding.

Dependencies:
- Heavy integration with libabigail headers: corpus loading (`abg-corpus.h`, `abg-reader.h`, `abg-dwarf-reader.h`), diffing (`abg-comparison.h`), and tool helpers (`abg-tools-utils.h`).
- Uses helper APIs not defined here, such as `guess_file_type`, `build_corpus_group_from_kernel_dist_under`, `read_corpus_group_from_abixml_file`, `get_binary_paths_from_kernel_dist`, `check_file`, and `emit_prefix`.
- Depends on compile-time feature macros `WITH_CTF` and `WITH_BTF`.

Integration role:
- This is the thin orchestration layer between filesystem/kernel-distribution inputs and libabigail’s corpus/diff engine.
- It also mediates runtime policy via `environment env`, especially exported-interface-only analysis.

Risks:
- `parse_command_line` returns `false` for general parse failures, but `main` always reports “unrecognized option,” which can mislabel cases like too many positional operands.
- `--help` exits with status `1`, not `0`, which may be surprising in automation.
- If neither input is supplied or one side fails to load, the tool falls through to `ABIDIFF_ERROR` without detailed diagnostics here.
- `requested_fe_kind` can be overwritten if both `--ctf` and `--btf` are compiled in and passed; last matching branch wins implicitly.
- Suppression and whitelist file checks label errors with `"abidiff"` rather than `"kmidiff"`, suggesting reused messaging.

Study notes:
- Read this file as control-plane code; most ABI semantics live in the libabigail helpers it calls.
- The key extension points are option parsing, `diff_context` tuning, and corpus-group construction from kernel trees versus XML.
- Exit status is semantically meaningful: ABI change and incompatible change are accumulated as flags, not simple success/failure.

## `sources/libabigail/update-copyright.sh`
Purpose: maintenance script that bulk-updates copyright year strings in top-level source subdirectories.

Important symbols/configuration:
- Hard-coded year transition: `oldyear=2024`, `newyear=2025`.
- Iterates only `src include tools tests` and only extensions `cc` and `h`.
- Runs two `sed -i -r` substitutions per file:
  - converts ranges ending in `2024` to end in `2025`
  - converts single-year `2024` notices into `2024-2025`

Dependencies:
- POSIX shell plus external `find` and GNU-style `sed` with `-i -r`.
- Assumes repository layout with those four directories at the script’s working directory.

Integration role:
- Repository hygiene tooling, not build/runtime code.
- Intended for license-header maintenance across a constrained file set.

Risks:
- The search is `-maxdepth 1`, so nested source files are skipped.
- Unquoted `find` pattern `*.$ext` relies on shell behavior and current directory contents; if matching files exist in the caller’s cwd, glob expansion could alter the command before `find` sees it.
- Hard-coded years make it one-shot and require manual edits every cycle.
- `sed -i -r` is not portable to all `sed` implementations.

Study notes:
- This is narrowly scoped and intentionally simple; it is safe only if invoked from the expected repo root with GNU userland.
- If reused, first harden quoting and recurse policy before expanding coverage.
