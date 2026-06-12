# Research: sources/coccinelle/tools/pycocci

## Purpose
Provides a Python wrapper around `spatch` that adds requirement checks, job selection, git-based proof workflows, patch-series application, and compatibility fallbacks for older Coccinelle versions.

## Important APIs/Data Structures
- `Req` encapsulates binary/version checks and Linux-style version comparison.
- Git helpers (`git_init`, `git_checkout`, `git_commit_all`, `git_diff`, etc.) manage proof branches.
- `apply_patches` replays `.patch` files into a target tree.
- `spatch`, `spatch_old`, and `threaded_spatch` execute Coccinelle with native jobs support or manual multiprocessing fallback.
- `_main()` parses CLI flags and orchestrates the workflow.

## Control Flow
CLI parsing validates the SmPL file and target, discovers git state, optionally builds proof branches by applying a patch series, selects grep/index options based on `spatch` version and repository state, runs `spatch`, and optionally compares the transformed tree against the patch branch.

## Dependencies
Uses Python stdlib modules (`argparse`, `subprocess`, `tempfile`, `multiprocessing`, `uuid`, `os`, `re`, `shutil`) plus external commands `spatch`, `git`, `patch`, and optionally glimpse/gitgrep/coccigrep support inside `spatch`.

## Integration Points
Integrates directly with kernel-style git trees, Coccinelle command-line options, and patch directories named after the `.cocci` file. It is a user-facing automation layer rather than a library.

## Risks
The script assumes a clean and well-behaved git environment for proof mode, shells out extensively, and has some loose typing bugs (`args.jobs` compared as string/int). Error reporting is mostly procedural and can leave temporary branches behind unless cleanup succeeds.

## Test/Build Signals
No local unit tests are declared. Runtime signals are successful `spatch` execution, clean diff proofs, or explicit `OK`/`FAIL` output in non-verbose proof mode.
