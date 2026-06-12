# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-paths-multithreaded-separate-events.c

## Purpose
- Exercises path-format rendering for the two-thread deadlock example.
- This variant specifically checks separate-events text output with numbered notes split across threads.

## Important APIs/Data Structures
- The source defines just enough named functions and call sites for `diagnostic_plugin_test_paths.cc` to find a synthetic path anchor.
- Important expectations are encoded with `dg-line`, `dg-message`, formatter flags, and in some cases a structured validator.

## Control Flow
- The IPA pass scans functions and statements, synthesizes a `simple_diagnostic_path`, attaches it to one warning or error, and emits the diagnostic.
- The harness then checks either stderr text, SARIF substrings, or a parsed HTML/SARIF artifact.

## Dependencies
- Depends on `diagnostic_plugin_test_paths.cc`; scenario selection is effectively hard-coded by function names such as `PyList_New`, `fprintf`, `foo`, and `bar`.
- HTML and SARIF variants also depend on the testsuite artifact helpers.

## Integration Points
- Producer-side companion is `diagnostic_plugin_test_paths.cc`, whose `example_1`, `example_3`, and `example_4` routines map directly onto these harnesses.
- Output is validated inline through messages or JSON substring scans.

## Risks
- These tests are tightly coupled to event ordering, stack-depth formatting, and exact narrative text embedded in the plugin.
- Formatter changes can fail one variant while the abstract path remains correct.

## Test/Build Signals
- Text variants assert exact numbered events; the SARIF scan variant looks for code-flow fragments; structured variants run validator scripts.
- The multithreaded cases also assert thread identity and lock-acquisition order, not just the final warning text.
