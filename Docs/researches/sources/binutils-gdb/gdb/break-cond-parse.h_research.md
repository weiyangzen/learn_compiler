# Research: sources/binutils-gdb/gdb/break-cond-parse.h

Source group: `group-000285-ba61bf153367`
Grouped report: `Docs/researches/groups/group-000285-ba61bf153367_research.md`

## `sources/binutils-gdb/gdb/break-cond-parse.h`
Purpose: declares the breakpoint-argument parser interface and documents the accepted mixed syntax and default output semantics.

Important symbols/configuration:
- `create_breakpoint_parse_arg_string(const char *tok, gdb::unique_xmalloc_ptr<char> *cond_string, int *thread, int *inferior, int *task, gdb::unique_xmalloc_ptr<char> *rest, bool *force);`
- Contract details in comments:
  - extracts condition, thread, inferior, task, and force flag from one free-form token string,
  - returns `nullptr` for absent `cond_string`/`rest`,
  - uses `-1` for absent numeric selectors and `false` for absent `-force-condition`,
  - preserves unknown pre-`if` text in `rest`,
  - handles keywords appearing on either side of `if`.

Dependencies:
- Requires GDB ownership type `gdb::unique_xmalloc_ptr<char>` and the implementation in the `.c` file.
- No local logic; purely interface-level coupling.

Integration role:
- Defines the callable parser used by other GDB breakpoint-command code to normalize CLI input before breakpoint objects are created or validated.

Risks:
- API exposes multiple out-parameters and sentinel defaults, so callers must initialize and interpret results exactly as documented.
- `rest` behavior is subtle: it only captures unknown content before `if`, not arbitrary malformed suffixes after a parsed condition.

Study notes:
- The header comment is effectively the parser spec; it explains why both front and back scanning are required.
- The declaration name is longer than typical but descriptive; when studying call sites, look for transfer of ownership of `cond_string`/`rest` and exclusive handling of `thread`/`inferior`/`task`.
