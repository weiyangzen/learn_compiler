# Research: sources/gcc/contrib/testsuite-management/validate_failures.py

## Purpose

`validate_failures.py` is a GCC testsuite support script that compares actual DejaGNU `.sum` failures against an expected-failures manifest. It serves three adjacent workflows: validating a build against a target-specific `.xfail` manifest, generating a new manifest from current results, and comparing a patched build against a clean-build baseline. Its main value is providing a coarse-grained expected-failure mechanism outside per-test DejaGNU metadata, especially for release branches or development branches with many known failures.

## Important APIs and Data Structures

The central model is `TestResult`, which normalizes one negative DejaGNU outcome into:

- `attrs`: optional manifest attributes such as `flaky` or `expire=YYYYMMDD`.
- `state`: one of `FAIL`, `UNRESOLVED`, `XPASS`, or `ERROR`.
- `name`: test filename.
- `description`: remaining summary text, optionally scrubbed by `--srcpath`.
- `ordinal`: parse order within an `.exp` section, used for stable sorting.
- `tool` and `exp`: the surrounding DejaGNU tool/testsute context.

`TestResult` also exposes `ExpirationDate()` and `HasExpired()` for handling expiring expected failures, and defines ordering/hash/equality so results can be deduplicated and sorted. Equality intentionally ignores `attrs`, which means `flaky | FAIL: ...` and plain `FAIL: ...` collide and the first-seen form wins.

`ResultSet` subclasses `set` and adds parser state plus report formatting:

- `current_tool` / `current_exp`: current section while reading a manifest or `.sum`.
- `testsuites`: encountered `(tool, exp)` tuples used to support partial-result comparisons against a larger manifest.
- `MakeTestResult()`, `ResetToolExp()`, `Print()`, and `HasTestsuite()`.

Key parser helpers are all simple line classifiers or extractors:

- `SplitAttributesFromSummaryLine()`
- `IsInterestingResult()`
- `IsToolLine()`, `IsExpLine()`, `IsSummaryLine()`
- `IsInclude()` / `GetIncludeFile()`
- `IsNegativeResult()` / `GetNegativeResult()`

The main workflow helpers are:

- `ParseManifestWorker()` / `ParseManifest()`
- `ParseSummary()`
- `CollectSumFiles()`
- `GetResults()`
- `CompareResults()`
- `PerformComparison()`
- `CheckExpectedResults()`, `ProduceManifest()`, `CompareBuilds()`
- `GetBuildData()` and `GetManifestPath()` for build-tree discovery

## Control Flow

`Main()` defines an `optparse.OptionParser`, parses CLI options into the global `_OPTIONS`, normalizes the effective expiration comparison date, and dispatches into one of three modes:

1. `ProduceManifest()` when `--produce_manifest` is set.
2. `CompareBuilds()` when `--clean_build` is supplied.
3. `CheckExpectedResults()` as the default validation path.

In the default path, `CheckExpectedResults()` resolves the manifest path, parses expected failures from the manifest, discovers or accepts the actual `.sum` files, parses them into a `ResultSet`, optionally prints debug summaries, then calls `PerformComparison()`.

Manifest parsing is recursive. `ParseManifestWorker()` reads line-by-line and:

- ignores blank lines and comments,
- handles `@remove` by removing a previously expected result,
- handles `@include` by recursively parsing another manifest relative to the includer,
- consumes `.sum`-style tool/exp/summary boundary lines to maintain context,
- parses interesting result lines into `TestResult` objects,
- drops expired entries instead of adding them.

Summary parsing in `ParseSummary()` is structurally similar but is tailored to DejaGNU `.sum` files. It tracks tool and `.exp` sections, records encountered testsuites for partial-run support, assigns increasing ordinals to results, and collects only negative result states. Summary footer lines reset tool/exp context.

Comparison happens in two stages:

- `CompareResults()` computes unexpected actual failures (`actual - manifest`) and expected manifest failures no longer seen (`manifest - actual`), with special cases for `flaky` entries and partial testsuite runs.
- `PerformComparison()` optionally swaps those sets for `--inverse_match`, prints the relevant summaries according to verbosity, and returns a boolean success/failure status.

Exit codes are asymmetric: `Main()` returns `0` on success and `2` on comparison failure, while hard validation or parse problems call `Error()` and terminate immediately with exit code `1`.

## Dependencies

The file uses only Python standard-library modules:

- `datetime` for expiration-date handling
- `optparse` for CLI parsing
- `os` for filesystem traversal and path composition
- `re` for manifest/result parsing and source-path scrubbing
- `sys` for stderr and process exit

Operationally it depends on GCC/DejaGNU conventions rather than Python packages:

- top-level GCC build directories with a `Makefile`
- `srcdir =` and `target_alias=` entries in that `Makefile`
- DejaGNU `.sum` file formatting for tool, exp, and summary sections
- expected-failure manifests under `contrib/testsuite-management/<target>.xfail` unless overridden

## Integration Points

This script sits between GCC build outputs and the expected-failure manifest workflow:

- It reads the top-level build `Makefile` to infer `srcdir` and `target_alias`.
- It scans the build tree for `.sum` files unless explicit result files are supplied.
- It treats manifests as `.sum`-like result streams plus two custom directives, `@include` and `@remove`.
- It can compare one build against another by seeding a baseline result set from `--manifest` and/or `--clean_build`.
- Its textual output is structured so humans can inspect unexpected failures and, at higher verbosity, expected failures that disappeared.

The `--srcpath` regex is an integration shim for environments where result descriptions contain host-specific filesystem prefixes; both manifest parsing and `.sum` parsing can strip those prefixes so comparisons remain stable across machines.

## Risks

The script is intentionally lightweight, and that leaves several correctness and maintenance risks:

- `ResultSet.remove()` on `@remove` raises if the target entry was never added, so manifest ordering matters and malformed negative directives fail hard.
- Recursive `@include` processing has no cycle detection, so self-including or mutually recursive manifests can recurse indefinitely.
- Equality ignores attributes, which is useful for treating `flaky` as metadata, but it also means attribute changes on otherwise identical results are not represented distinctly.
- The parser relies on exact DejaGNU formatting for tool, exp, and summary lines; format drift in `.sum` files would silently reduce detection or cause parse errors.
- `GetMakefileValue()` uses simple prefix matching rather than a real make parser, so unusual whitespace or variable formatting could break build discovery.
- Expiration support applies to parsed results in both manifests and `.sum` files, but the in-code comment in `ParseSummary()` indicates uncertainty about the `.sum`-side use case, suggesting a feature edge that may be under-tested.
- The script returns comparison failure as exit code `2`, not `1`; callers that only check nonzero may be fine, but tooling that expects a single generic failure code may need to account for that distinction.

## Test/Build Signals

The file itself exposes several signals that are useful when validating behavior:

- A valid GCC top-level build directory requires `Makefile` presence, plus readable `srcdir =` and `target_alias=` values unless both `--manifest` and `--results` are supplied manually.
- Default verbosity is `3`, which prints chosen manifest paths, build/source metadata, and discovered result sources; higher levels add expired-entry warnings and full debug dumps.
- `ProduceManifest()` refuses to overwrite an existing manifest unless `--force` is set.
- Successful validation requires that every actual negative result is present in the expected set after path scrubbing and expiry filtering.
- Partial test runs are expected to work: `CompareResults()` suppresses “missing expected failure” warnings for manifest entries from testsuites not seen in the actual result set.
- The script’s output format is self-hosting: `ResultSet.Print()` emits the same boundary structure that manifest parsing understands, which is why produced manifests can be fed back into later validation runs.
