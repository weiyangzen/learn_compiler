# Research: sources/coccinelle/parsing_cocci/git_grep.ml

## Purpose
This module runs `git grep` as a file pre-filtering backend. Given a directory, a list of query fragments, and path suffix constraints, it returns the intersection of files matching all query clauses.

## Important APIs/data structures
- `exception Failed`: internal signal for shell-command failure.
- `interpret : string -> string list -> string -> string list option`: public entrypoint.
- `collect`: helper that executes one `git grep -l -w` query and filters out generated `.in.c` and `.in.h` files.

## Control flow
1. `interpret` maps each query string through `collect`.
2. `collect` shells out to `git grep -l -w <query> -- <suffixes>` inside the requested directory.
3. Exit codes `0` and `1` are treated as normal; anything else raises `Failed`.
4. Matching file lists are filtered to skip `.in.c` and `.in.h`.
5. `interpret` intersects all per-query file lists with `Common.inter_set`.
6. On success it prefixes each relative path with `dir`; on command failure it returns `None`.

## Dependencies
- `Common.cmd_to_list_and_status` runs the shell command and decodes status.
- `Common.inter_set` computes the intersection across query results.
- Uses `Unix.process_status` values from `Common` call results.

## Integration points
- Fits the same optimization layer as other constant scanners, but specifically targets Git-backed working trees.
- The `suffixes` argument implies callers control the pathspec scope, likely to restrict matching to source-like files.
- Returning `None` on backend failure lets higher-level code fall back or continue without git-grep optimization.

## Risks
- The shell command is string-formatted directly; quoting/escaping depends on callers preparing safe query fragments and suffixes.
- It assumes execution inside a Git repository and availability of the `git` executable.
- Treating exit code `1` as normal means “no matches” and “pattern absent” are intentionally not errors.
- Filtering only `.in.c` and `.in.h` is a narrow heuristic and may miss other generated-file patterns.

## Test/build signals
- The module’s behavior is externally visible through command exit codes and returned file lists.
- Backend health is inferred at runtime; there are no local self-checks besides `Failed`.
- The `.mli` restricts the public surface to a single function, which helps integration tests pin behavior.
