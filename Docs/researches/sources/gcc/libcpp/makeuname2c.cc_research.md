# Research: sources/gcc/libcpp/makeuname2c.cc

## Purpose
`makeuname2c.cc` is a standalone generator that converts Unicode name data into the compact `uname2c.h` tables used by libcpp for Unicode name to code point lookup. It ingests `UnicodeData.txt` plus `NameAliases.txt`, validates special generated-name ranges, then emits a deduplicated dictionary string, a serialized radix tree, generated-range metadata, and a maximum-name-length constant.

## Important APIs/data structures
- `struct entry`: stores one Unicode name or accepted alias plus its target code point.
- `struct generated generated_ranges[]`: hard-coded metadata for Unicode NR1/NR2 generated names such as Hangul syllables and ideograph ranges; fields include `low`, `high`, `max_high`, `idx`, and `ok` for validation progress.
- `struct node`: radix-tree node with sibling/child links, key slice, encoded code point, dictionary offset fields, and size bookkeeping for serialization.
- `read_table(char *fname, bool aliases_p)`: parses either Unicode data or alias data, filters unsupported aliases, coalesces generated-name prefixes, and appends normalized `entry` records.
- `node_add`, `append_nodes`, `size_nodes`, `write_nodes`: build the radix tree in memory, flatten it, size the serialized encoding, and write the final byte stream.
- `build_radix_tree()`: global orchestration for sorting entries, validating assumptions, deduplicating key substrings into `dict`, and filling `tree`.
- `write_dict`, `write_tree`, `write_generated`: emit the generated C arrays.
- `main(int argc, char **argv)`: top-level driver for parsing inputs and printing the generated header fragments.

## Control flow
`main` requires exactly two inputs, initializes any missing `max_high` values in `generated_ranges`, reads `UnicodeData.txt`, then reads `NameAliases.txt`. `read_table` parses semicolon-delimited records, skips comment/empty alias lines, rejects code points above `0x10ffff`, ignores most angle-bracket synthetic names, and specially validates generated-name ranges by mapping their prefixes to surrogate-coded placeholders starting at `GENERATED`.

After ingestion, `build_radix_tree` verifies every generated range was fully covered, sorts `entries` alphabetically, rejects duplicate names, and inserts each string into a compressed radix tree via `node_add`. It then flattens all nodes into `nodes[]`, sorts by decreasing `key_len`, finds reusable substrings for the shared dictionary, computes node sizes and child offsets, allocates `dict` and `tree`, and serializes the custom bytecode format. Final output is emitted in fixed order: copyright block, dictionary table, tree table, generated-range tables, and `uname2c_max_name_len`.

## Dependencies
- Standard C/C++ runtime headers only: `stdio.h`, `string.h`, `stdint.h`, `ctype.h`, `limits.h`, `stdarg.h`, `stdbool.h`, `stdlib.h`, `assert.h`.
- External runtime inputs are the Unicode Consortium files passed on the command line.
- The file depends on downstream consumers understanding the serialized tree layout described in the opening comment.

## Integration points
- The generated output feeds libcpp’s Unicode-name lookup implementation, explicitly called out in comments as relied on by `charset.cc` for UAX44-LM2 matching semantics.
- `generated_ranges` encodes assumptions about Unicode name-generation rules; any upstream Unicode format change requires this generator and the consumer tables to stay in sync.
- The emitted arrays are intended to be redirected into `uname2c.h`, not linked as a normal object file.

## Risks
- The tree encoding is space-optimized and assumption-heavy: node key lengths must stay below 64 and dictionary offsets below 65536, otherwise generation fails.
- Generated-range validation is strict. Unicode data drift, especially around `<..., First>` / `<..., Last>` conventions, will terminate generation.
- A comment notes an important consumer invariant: if a node key ends with `-`, all children must start alphanumerically. Violations require consumer-side changes in `charset.cc`.
- The dictionary substring reuse pass is quadratic-to-cubic in practice (`O(num_nodes^2 * max_key_len)`), which is acceptable now but sensitive to future table growth.

## Test/build signals
- This file is a build-time generator, not a library entry point.
- Success is signaled by producing valid C initializers for `uname2c_dict`, `uname2c_tree`, `uname2c_pairs`, `uname2c_generated`, and `uname2c_max_name_len`.
- Failure paths are explicit `fail(...)` exits for malformed input, uncovered Unicode ranges, duplicate names, or encoding-size overflow.
- The intended invocation is documented at the top: `./makeuname2c UnicodeData.txt NameAliases.txt > uname2c.h`.
