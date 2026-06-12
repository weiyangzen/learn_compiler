# Research: sources/distcc/src/dotd.c

## Purpose
`dotd.c` handles dependency-file (`.d`) bookkeeping for distributed compilation. It can rewrite server-produced dependency files into client-appropriate form and infer where dependency output should live from compiler arguments and environment variables.

## Important APIs/Data Structures
- `dcc_cleanup_dotd(...)`: rewrites a generated `.d` file, replacing the server-side output target and trimming a synthetic root prefix from dependency paths.
- `dcc_get_dotd_info(...)`: determines whether dependency output is expected, where it should be written, whether the command already sets an explicit dependency target, and any target extracted from `DEPENDENCIES_OUTPUT`.
- Internal helper `dcc_strgraft(...)`: replaces the first occurrence of a substring within a bounded buffer.
- Constant `MAX_DOTD_LINE_LEN`: line-size assumption for compiler-generated dependency files.

## Control Flow
`dcc_cleanup_dotd()` opens the source `.d`, creates a temp destination, processes each line, aborts if a line exceeds the assumed bound, substitutes the target name, strips the masqueraded root directory, and writes the rewritten file. `dcc_get_dotd_info()` scans argv for `-M*`, `-MF`, `-MT`, `-MQ`, and `-o`, checks `DEPENDENCIES_OUTPUT`, and if necessary calls `dcc_scan_args()` to synthesize a default `.d` filename from the input or output path.

## Dependencies
The file depends on `arg.c` scanning logic, temp-file and filename helpers from distcc utilities, environment access, and standard file I/O.

## Integration Points
`compile.c` uses `dcc_get_dotd_info()` when preparing server-side-cpp jobs and deciding whether to retrieve a `.d` file from the server. Rewritten `.d` files help map server paths back into the client's local view.

## Risks
The line-length bound is heuristic; unexpectedly long compiler dependency lines cause hard failure. The option parser intentionally does not support every dependency-related environment or `-Wp` variant, and comments call this out. String grafting and root trimming operate on plain text, so malformed or unusual `.d` formats may not rewrite cleanly.

## Test/Build Signals
Important signals are correct detection of dependency-output expectations, correct `.d` filename inference across `-MF`, `DEPENDENCIES_OUTPUT`, and implicit-output cases, and successful path rewriting for server-generated dependency files.
