## `sources/binutils-gdb/gdb/break-cond-parse.c`
Purpose: implements parsing of GDB breakpoint argument suffixes that may contain a free-form `if` condition plus optional `thread`, `inferior`, `task`, and `-force-condition` modifiers, then converts them into structured outputs for breakpoint creation.

Important symbols/configuration:
- `enum class parse_direction { forward, backward }`: drives tokenization from either end of the input string.
- `find_next_token(const char **, parse_direction)`: low-level space-delimited token extraction; returns `std::string_view` slices into the original buffer.
- `struct token`: typed token wrapper with `type::{CONDITION, THREAD, INFERIOR, TASK, REST, FORCE}`, debug formatting, and `extend()` for merging adjacent source spans back into the condition text.
- `parse_all_tokens(const char *str)`: core heuristic parser. It scans forward until `if`, then scans backward from the end to recover trailing modifiers without prematurely splitting condition text that happens to mention keywords like `thread`.
- `create_breakpoint_parse_arg_string(...)`: public entry point. Initializes defaults, parses tokens, validates exclusivity (`thread` vs `inferior` vs `task`), resolves IDs, and returns owned copies via `unique_xmalloc_ptr<char>`.
- `#if GDB_SELF_TEST`: embeds parser self-tests and registers them with `INIT_GDB_FILE`.

Dependencies:
- GDB support/utilities: assertions, selftest framework, debug output, `savestring`, `startswith`, `skip_spaces`, `skip_to_space`, exception/error machinery.
- Breakpoint/thread/inferior/task integration: `parse_thread_id`, `is_thread_id`, `find_inferior_id`, `valid_task_id`, `thread_info`, `inferior`.
- Test harness support: `test-target.h`, `scoped-mock-context.h` for mock thread/inferior context.
- `ada-lang.h` is included because `valid_task_id` is Ada task related.

Integration role:
- This is the parsing boundary between the CLI `break` command’s loose syntax and the stricter internal representation used by breakpoint setup.
- It preserves backward compatibility around `-force-condition` adjacency and ambiguous keyword-like text inside conditions.

Risks:
- Tokenization is whitespace-based and heuristic; correctness depends on later semantic validation to distinguish real modifiers from condition text.
- `startswith` allows abbreviations, so ordering matters (`thread` must be checked before `task`); future keyword additions could introduce ambiguity.
- `token::extend()` assumes contiguous spans from the original buffer; misuse elsewhere would corrupt reconstructed condition ranges.
- Backward scan logic relies on pointer arithmetic and boundary assertions; safe here, but brittle if tokenization rules change.
- Numeric parsing uses `strtol` and only checks `> INT_MAX`, not negative values in this file; downstream validity checks must remain authoritative.

Study notes:
- The most important behavior is the two-phase parse: forward until `if`, then backward from the end to peel off valid trailing modifiers while merging invalid ones back into the condition.
- Self-tests document intended edge cases well, especially `if ( foo == thread )` and `if foo == thread 1`, which show how ambiguous suffixes are resolved.
- Error reporting is intentionally deferred: `parse_all_tokens` records `REST` instead of throwing so higher-priority semantic errors can surface first.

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
