# Research: sources/binutils-gdb/sim/testsuite/local.mk

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/local.mk`
- Purpose: Automake fragment driving simulator testsuite execution, `site-sim-config.exp` generation, and DejaGnu parallel/single-job behavior.
- Important symbols/configuration: `EXTRA_DEJAGNU_SITE_CONFIG`, `DO_RUNTEST`, pattern rules for `check/%.exp`, `check-DEJAGNU-{parallel,single}`, and cleanup of `testrun.{sum,log}`. `site-sim-config.exp` captures `SIM_PRIMARY_TARGET`, dirs, and `SIM_TOOLCHAIN_VARS`.
- Dependencies/integration: integrates automake, `runtest`, Expect, per-test `.exp` files, and `dg-extract-results.sh`. Included via `include %D%/common/local.mk`.
- Risks: parallel mode shells out through `find`/`sed`/backticks, so portability depends on GNU userland (`find -printf`). Rule patterns intentionally ignore config/lib `.exp` directories.
- Study notes: key file for understanding how the tests are discovered and how out-of-tree object/result directories are structured.
