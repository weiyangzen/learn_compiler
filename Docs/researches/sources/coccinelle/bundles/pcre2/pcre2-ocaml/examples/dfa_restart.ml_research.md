# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/examples/dfa_restart.ml

## Purpose
Interactive demonstration of incremental DFA matching with restartable workspace state.

## Important APIs/Data Structures
- `new_workspace` allocates the integer workspace array.
- `show_array` renders match offsets.
- Uses `Pcre2.regexp` and `Pcre2.pcre2_dfa_match` with flags such as `` `PARTIAL_SOFT `` and `` `DFA_RESTART ``.

## Control Flow
The program compiles a pattern from argv, then repeatedly reads user input. A complete match prints offsets and resets state; a partial match asks for more input and resumes DFA matching with the same workspace and restart flag.

## Dependencies
Depends on `Pcre2`, `Printf`, and stdin line IO.

## Integration Points
Illustrates the specific API niche where PCRE2's DFA matcher is preferable: progressive matching across input segments with partial-state carry-over.

## Risks
The program documents one of the library's sharp edges: workspace sizing. It also demonstrates that DFA offsets are not enough for subgroup extraction, which can surprise users expecting normal match semantics.

## Test/Build Signals
Manual interaction is the signal: partial matches should prompt continuation, successful matches should print the workspace result array, and workspace-size/internal errors should be surfaced cleanly.
