# Research: sources/gcc/gcc/opt-gather.awk

## Purpose
Collects multiple `.opt` source files into one sorted stream of logical records for later option-code generators.

## Important APIs/data structures
- `sort(ARRAY, ELEMENTS)`: simple in-place insertion/bubble-style sort on the record array.
- `record[]`: stores each logical option record, with multiline fields joined using `SUBSEP`.
- `numrec` and `flag`: track record count and whether the parser is in the middle of a multiline record.

## Control flow
`BEGIN` initializes counters. Blank lines and `;` comments reset record accumulation. A line starting in column 1 begins a new logical record if no record is active; otherwise it is appended to the current record with `SUBSEP`. `END` sorts the gathered records lexicographically and prints them one per line.

## Dependencies
- Assumes input `.opt` files use GCC's record formatting rules: comments/blank lines separate records and meaningful lines begin at column 1.
- Intended as upstream input to `opt-read.awk` and code generators that split fields on `SUBSEP`.

## Integration points
This script is an early normalization stage in the option-generation toolchain. By sorting and flattening records, it gives downstream scripts deterministic input independent of original file order and record line breaks.

## Risks
- The sort is `O(n^2)` and intentionally simple; acceptable for current option-file sizes, but not scalable.
- Parsing is format-sensitive; unexpected indentation or comment style would merge or split records incorrectly.
- Lexicographic sorting can change precedence expectations if any downstream tool accidentally relies on source order.

## Test/build signals
Used as a build-time text transformation. Failures usually appear indirectly as malformed downstream option tables or changed generator output. No selftests are embedded.
