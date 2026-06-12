# Research: sources/gcc/ar-lib

## Purpose
`sources/gcc/ar-lib` is a shell wrapper that translates GNU `ar`-style invocations into forms accepted by Microsoft `lib.exe`. Its role is compatibility: build systems can keep using archive-style actions such as replace, delete, extract, and list, while the wrapper maps them onto Windows-host archive operations and path conventions.

## Important APIs/Data Structures
- Shell functions are the core API surface:
  - `func_error` emits an error message and exits.
  - `func_file_conv` lazily converts absolute build paths into host-native Windows paths using `cmd`, `cygpath`, or `winepath`.
  - `func_at_file` expands `@FILE` member lists and replays archive operations for each entry.
- Parsed action flags are stored in state variables: `delete`, `extract`, `list`, `quick`, `replace`, `index`, and `create`.
- `AR`, `orig_archive`, `archive`, and `file_conv` hold the effective archive tool command and filename state during translation.

## Control Flow
The script starts with command-line validation and help/version handling. It expects at least `PROGRAM ACTION ARCHIVE`, with optional additional archive-tool flags such as `-lib`, `-LTCG`, `-MACHINE*`, and other Microsoft-specific switches that are appended to `AR` before action parsing begins.

It then strips the leading dash from the requested action string and walks each action character, setting booleans for the supported GNU-style operations. A validation pass rejects invalid combinations, such as multiple primary actions or missing actions.

Execution then branches by operation family:
- Delete: verifies the archive exists, then removes each listed member with `-REMOVE`, expanding `@FILE` lists when needed.
- Extract: verifies the archive exists, then either extracts specified members or lists all members and extracts them one by one.
- Quick/replace: optionally creates a new archive, converts member paths, preserves `@FILE` semantics for lib.exe, and invokes `-OUT:` with the existing archive as an input when replacing.
- List: verifies the archive exists and runs `-LIST`.

Path conversion is only applied where needed. Absolute archive/member paths are normalized for MinGW, Cygwin, or Wine hosts, but `@FILE` contents are intentionally not converted because downstream tools may expect preconverted names.

## Dependencies
- Requires a shell environment plus standard helpers like `uname`, `sed`, `cat`, and `read`.
- Requires a Microsoft-compatible archive tool, usually `lib.exe`, passed in as the first argument.
- Optionally depends on `cygpath` or `winepath` for host-path translation.
- The file notes that it is maintained in Automake, so GCC consumes it as an imported helper rather than a project-specific implementation.

## Integration Points
- Used by generated build systems when the host archive tool is Microsoft `lib.exe` but build recipes assume `ar` semantics.
- Integrates with Windows-hosted GCC or related GNU build flows that still pass GNU archive action strings.
- Supports archive member indirection via `@FILE`, which is important for long command lines and toolchain interoperability.

## Risks
- The wrapper implements only a subset of GNU `ar` modifiers. `u` and `v` are explicitly ignored, which may hide intent differences in calling build logic.
- Path handling is host-sensitive and partly heuristic. Incorrect `uname` detection or missing conversion helpers can produce malformed Windows paths.
- The script uses shell `eval` on `@FILE` content in `func_at_file`, so malformed contents or unusual quoting can cause parsing surprises.
- Archive existence checks are based on the original path before conversion in some branches, which is correct for local shell visibility but can be a subtle source of confusion during debugging.

## Test/Build Signals
- There is no embedded test harness, but the expected behavioral signals are successful completion of translated `delete`, `extract`, `replace`, and `list` operations against `lib.exe`.
- `--help` and `--version` provide quick smoke-test entry points for wrapper availability.
- Build-system success on Windows hosts is the practical signal that this script is correctly bridging GNU archive rules to Microsoft tooling.
