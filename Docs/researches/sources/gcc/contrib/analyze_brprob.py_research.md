# Research: sources/gcc/contrib/analyze_brprob.py

## Purpose
Analyzes GCC IPA profile dump files to quantify branch prediction heuristics. It computes branch counts, edge coverage, hit rates, and loop-iteration summaries, and can optionally rewrite heuristic probabilities in `predict.def`.

## Important APIs/data structures
- Helper functions: `percentage`, `average`, `average_cutoff`, `median`.
- `PredictDefFile`: parses `predict.def`, records existing predictor values, optionally rewrites `HITRATE(...)` constants.
- `Heuristics`: per-edge tuple container with `count`, `hits`, `fits`.
- `Summary`: aggregates edges for one heuristic and formats reporting metrics.
- `Profile`: owns heuristic-name to `Summary` mapping plus loop-iteration samples.
- CLI arguments: dump file path, sort mode, optional `predict.def`, optional in-place rewrite, coverage threshold, verbose mode.

## Control flow
Argument parsing happens at module load. The script then streams the supplied dump file, recognizing `;;heuristics;...` records and `profile-based iteration count` lines. Each heuristics record is normalized through `Profile.add`, which flips hit counts when the predictor probability is below 50% so statistics reflect the predicted direction.

After ingesting the dump, `Profile.dump` optionally loads and updates `predict.def`, splits “aggregate” heuristic groups from regular heuristics, and prints tabular summaries sorted according to the requested metric. If loop iteration data exists, it also prints average, median, and trimmed-average iteration counts.

## Dependencies
- Standard library: `sys`, `os`, `re`, `argparse`, and `math`.
- Input contract is GCC’s `-fdump-ipa-profile-details` output format.
- Optional integration with GCC’s `predict.def`.

## Integration points
- Used manually or from `analyze_brprob_spec.py` to interpret collected `.profile` dumps.
- Intended to inform updates to GCC branch prediction heuristics, especially `predict.def` hitrate constants.
- Output is human-oriented and suitable for heuristic tuning discussions rather than machine-stable APIs.

## Risks
- Parsing is format-fragile: it asserts exactly eight semicolon-separated fields on heuristics lines.
- `args` is global and read inside class methods, which makes the module script-oriented and hard to reuse.
- `PredictDefFile.parse_and_modify` rewrites files in place when `--write-def-file` is set, so misuse can mutate checked-in GCC tuning data.
- Sorting path for `coverage` uses `x.count` rather than `x.count()`, which depends on method-object ordering behavior and looks like a latent bug.

## Test/build signals
- A valid run requires concatenated GCC `.profile` dumps generated from profile-use compilation with profile details enabled.
- Presence of non-empty tables and loop-count summaries indicates the parser matched current dump syntax.
- When used with `--def-file`, diffing the modified `predict.def` is the key verification signal.
