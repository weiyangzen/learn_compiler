# Research: sources/cmake/Tests/RunCMake/cmake_language/defer_get_call_ids_id-stderr.txt

## Purpose
`sources/cmake/Tests/RunCMake/cmake_language/defer_get_call_ids_id-stderr.txt` belongs to the
`cmake_language()` RunCMake suite. It captures the expected standard-error pattern for one negative
or warning-oriented scenario, so the harness can assert that diagnostics are emitted with the right
shape and failure mode. The file is 206 bytes across approximately 4 line(s). Its leading non-empty
content is `^CMake Error at defer_get_call_ids_id\.cmake:1 \(cmake_language\): |   cmake_language
DEFER GET_CALL_IDS does not accept ID or ID_VAR\. | Call Stack \(most recent call first\):`. Nearby
assigned companions include `defer_get_call_ids_id-result.txt`, `defer_get_call_ids_id.cmake`,
`defer_get_call_ids_id_var-result.txt`, `defer_get_call_ids_id_var-stderr.txt`, and 1 more.

## Important APIs/Data Structures
The file defines no callable API. Its effective data structures are the golden lines, regex
fragments, exit markers, and literal tokens that the harness compares against observed process
output. Notable in-file tokens include `CMake`, `Error`, `at`, `defer_get_call_ids_id`, and 4 more.

## Control Flow
The file has no intrinsic control flow. The surrounding scenario executes a CMake or CTest command,
captures the corresponding stream, and compares the emitted text against this fixture, often
treating the content as a regular-expression style oracle.

## Dependencies
The file depends primarily on the shared conventions of the `cmake_language()` RunCMake suite:
stable relative paths, harness naming rules, and the command under test. It has no heavyweight
standalone dependency graph. Assigned neighboring fixtures include `defer_get_call_ids_id-
result.txt`, `defer_get_call_ids_id.cmake`, `defer_get_call_ids_id_var-result.txt`,
`defer_get_call_ids_id_var-stderr.txt`, and 1 more.

## Integration Points
This fixture integrates with the `cmake_language()` RunCMake suite as an expected-output artifact
for the `defer_get_call_ids_id-stderr.txt` scenario. The harness resolves it by naming convention
alongside the scenario script and compares observed process status or stream content against this
file.

## Risks
Key risks are that golden output can become brittle if upstream wording, whitespace, path rendering,
or platform-specific diagnostics change; because the file participates in a larger fixture set,
renaming or relocating it would silently break lookup-by-convention even if the content stayed the
same.

## Test/Build Signals
Useful test/build signals include location under `sources/cmake/Tests/RunCMake/` marks it as test
infrastructure rather than production CMake code; the `defer_get_call_ids_id-stderr.txt` suffix
tells the harness which observable channel or status this fixture validates; the assigned peer set
in the same directory shows the scenario is part of a matrix rather than an isolated one-off
fixture; the file currently weighs 206 bytes over about 4 line(s), which is consistent with focused
regression fixtures.
