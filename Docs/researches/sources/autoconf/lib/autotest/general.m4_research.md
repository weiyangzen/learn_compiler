# Research: sources/autoconf/lib/autotest/general.m4

## Purpose
This file is the core Autotest macro library for constructing shell-based test suites. It defines the initialization path for a generated `testsuite` script, the macros authors use to declare test groups and assertions, and the diversion layout used to assemble final output in a predictable order.

## Important APIs/data structures
- `AT_INIT`: top-level entry point that starts a test suite, validates package metadata such as `AT_PACKAGE_BUGREPORT`, initializes counters, installs `_AT_FINISH` via `m4_wrap`, and emits the main shell scaffold.
- `_AT_DEFINE_INIT` and `_AT_DEFINE_SETUP`: guard macros that make exported APIs fail fast when used before `AT_INIT` or outside an `AT_SETUP`/`AT_CLEANUP` block.
- `AT_SETUP`, `AT_CLEANUP`, `AT_BANNER`: the test-group lifecycle API. `AT_SETUP` allocates group metadata, `AT_CLEANUP` closes the group and serializes it into the `TEST_GROUPS` diversion, and `AT_BANNER` groups tests for user-facing output.
- `AT_CHECK`, `AT_CHECK_UNQUOTED`, `_AT_CHECK`, `_AT_CHECK_EXIT`: the assertion and command-execution layer. These run shell snippets, capture `stdout`/`stderr`, compare outputs, and mark pass/fail/skip states.
- `AT_FAIL_IF`, `AT_SKIP_IF`, `AT_XFAIL_IF`, `AT_CAPTURE_FILE`, `AT_DATA`, `AT_DATA_UNQUOTED`, `AT_PREPARE_TESTS`, `AT_PREPARE_EACH_TEST`, `AT_TEST_HELPER_FN`: helper APIs for per-group state, fixture creation, and shared setup code.
- `_m4_divert(...)` names a large diversion map, including `DEFAULTS`, argument parsing phases, help/version blocks, banner setup, test preparation, `TEST_SCRIPT`, and `TEST_GROUPS`. These diversions are the primary data structure for staging generated shell code before final undiversion.
- Shell variables emitted by `AT_INIT` and `_AT_FINISH` form the runtime state model: examples include `at_groups`, `at_jobs`, `at_verbose`, `at_suite_dir`, `at_job_fifo`, `at_help_all`, `at_format`, and per-result lists like `at_pass_list`/`at_fail_list`.

## Control flow
`AT_INIT` is the root of expansion. It forbids stray `AT_*` tokens, defines test-suite metadata, clears the inherited M4sh `BODY` diversion banner, then emits shell defaults and option-processing scaffolding into ordered diversions. `_AT_FINISH`, scheduled with `m4_wrap`, closes generation by materializing formatting state such as `at_format`, help text, selected groups, runtime directories, `PATH`, logging descriptors, job control, and summary reporting.

Test authors interact with the mid-level API. `AT_SETUP` increments `AT_ordinal`, records description/xfail state/line origin, and opens a group context guarded by `_AT_DEFINE_SETUP`. Group bodies then call fixtures or assertions such as `AT_DATA` and `AT_CHECK`. `AT_CLEANUP` serializes the accumulated body into the generated shell script and resets context. At runtime, the generated shell driver parses CLI options, prepares helper directories and FIFOs, dispatches one or more groups, runs each group in a subshell, captures artifacts, and finally computes summary totals and exit status.

The hot path inside assertions is `_AT_CHECK`. It runs the requested commands, captures `stdout`/`stderr` into files, applies traceability decisions through `_AT_DECIDE_TRACEABLE`, dispatches expected-output comparisons via `AT_DIFF_STDOUT(...)` and `AT_DIFF_STDERR(...)`, and toggles result markers consumed later by the suite summary.

## Dependencies
- Depends on GNU M4 primitives and M4sugar helpers such as `m4_define`, `m4_defun`, `m4_wrap`, `m4_map_args`, `m4_set_*`, `m4_bregexp`, and diversion operations.
- Builds on M4sh APIs including `AS_INIT`, `AS_PREPARE`, `AS_ME_PREPARE`, `AS_IF`, `AS_CASE`, `AS_HELP_STRING`, `AS_ESCAPE`, `AS_ECHO`, and shell-sanitization behavior from `lib/m4sugar/m4sh.m4`.
- Expects package metadata macros like `AT_PACKAGE_STRING` and `AT_PACKAGE_BUGREPORT`, typically provided from package-specific `.m4` files.
- Runtime shell logic uses standard tools such as `sed`, `date`, `diff`, `pwd`, and filesystem primitives; parallel execution also relies on FIFOs and file descriptors `5`, `6`, and `7`.

## Integration points
- `sources/autoconf/lib/autotest/specific.m4` extends this file through `_AT_DEFINE_SETUP` by adding specialized assertions such as `AT_CHECK_EUNIT`.
- `lib/autotest/autotest.m4f` in the build is produced from this file and its peers via `freeze.mk`/`local.mk`, so changes here affect distributed frozen macro bundles.
- The Emacs mode in `sources/autoconf/lib/emacs/autotest-mode.el` is editor support for the APIs defined here, notably `AT_SETUP`, `AT_DATA`, and `m4_define`/`m4_defun`.
- Generated testsuite scripts consume `atconfig`, `atlocal`, helper directories, and command-line options; those runtime artifacts are laid out by this file’s shell template.

## Risks
- The file is highly order-sensitive because diversions define both semantic phases and final script layout. A misplaced diversion append can silently generate malformed shell.
- `_AT_DEFINE_INIT` and `_AT_DEFINE_SETUP` intentionally make misuse fatal; adding new public macros without the same guard style can weaken diagnostics and allow subtle expansion-order bugs.
- `_AT_DECIDE_TRACEABLE` is performance-sensitive and explicitly in a hot path. More complex parsing here can slow large suites noticeably.
- Runtime behavior depends on shell portability, file descriptors, FIFO semantics, and external tool output. Small shell changes can break parallel execution, logging, or expected-output comparisons on edge platforms.

## Test/build signals
- `sources/autoconf/lib/local.mk` distributes this file as part of `dist_autotestlib_DATA`, includes it in `TAGS_FILES`, and subjects it to `forbidden_patterns_files` checks.
- `sources/autoconf/lib/freeze.mk` includes this file in `autotest_m4f_dependencies`, so `lib/autotest/autotest.m4f` rebuilds when it changes.
- The file embeds extensive self-documentation around runtime summary generation, option parsing, and assertion behavior; the generated Autotest suite is the practical validation path for edits here.
