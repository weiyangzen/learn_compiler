# Research: sources/gcc/contrib/patch_tester.sh

## Purpose
Continuously watches a directory of prepared GCC patches, checks out the requested SVN revision/branch, builds patched and pristine trees, runs test suites, compares failures, and optionally emails a report back to the submitter.

## Important APIs/Data Structures
State is organized under `PATCHES`, `STATE`, `BUILD`, and a transient `TESTING` area with `pristine`, `patched`, and `report` subtrees. Major functions are `update`, `apply_patch`, `bootntest`, `bootntest_pristine`, `bootntest_patched`, `regtest`, `compare_passes`, `write_report`, and `announce`. Metadata is read from structured headers embedded in the patch file itself.

## Control Flow
After option parsing and initial checkout/bootstrap setup, the script loops forever or until `-stop`, selecting the oldest queued patch when system load is below the watermark. For each patch it can verify GPG signature, switch the source tree to the requested SVN branch/revision, build and test the patched tree, build or reuse a cached pristine baseline for the same revision, compare FAIL/PASS sets, write a report, and archive results.

## Dependencies
Requires `svn`, `patch`, `make`, `mutt`, `gpg`, `awk`, `grep`, and a buildable GCC checkout. It also depends on `config.guess`, `contrib/gcc_update`, and `contrib/compare_tests` inside the source tree.

## Integration Points
Pairs with `prepare_patch.sh`, which creates the metadata headers it consumes. It integrates queue directories, cached baseline results, compiler artifacts, and email notifications into one mostly unattended regression-testing loop.

## Risks
The script is explicitly unsafe for untrusted patches because it applies and builds arbitrary code. It assumes an SVN-era GCC workflow, performs destructive cleanups, uses shell `eval` for user-provided configure/make/check options, and serializes complex state in plain directories that are easy to corrupt.

## Test/Build Signals
Build/test logs are persisted per patch under archived state directories, with separate configure/bootstrap/check captures and summarized `failed`, `passes`, and `regress` files. Success is determined by comparing patched failures against the pristine baseline rather than by raw `make check` exit status alone.
