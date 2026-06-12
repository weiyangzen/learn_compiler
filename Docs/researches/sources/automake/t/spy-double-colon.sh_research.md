# Research: sources/automake/t/spy-double-colon.sh

## Purpose
Check whether double colon rules work.  The Unix V7 make manual mentions double-colon rules, but POSIX does not.  They seem to be supported by all Make implementation as far as we can tell. This test case is a spy: we want to detect if there exist implementations where these do not work.  We might use these rules to simplify the rebuild rules (instead of the $? hack). The script is a focused shell regression test that stages a minimal Automake project and verifies one specific generation or parser behavior.

## Important APIs/Data Structures
- The script mostly uses the shared shell harness API and simple heredoc-built fixture files rather than complex internal data structures.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `make`.

## Integration Points

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.

## Test/Build Signals
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `test x"$(cat a)" = x`; `test "$(cat a)" = "rule1"`; `test "$(cat a)" = "rule2"`.
