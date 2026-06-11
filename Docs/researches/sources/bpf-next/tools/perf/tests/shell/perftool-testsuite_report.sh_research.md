# Research: sources/bpf-next/tools/perf/tests/shell/perftool-testsuite_report.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/perftool-testsuite_report.sh`
Same orchestration pattern as the probe driver, but for the `base_report` subtree and without a root requirement. It exports `PERFSUITE_RUN_DIR`, runs executable `setup.sh`/`test_*`, and cleans logs unless `PERFTEST_KEEP_LOGS=y`. Dependencies and integration role mirror the probe driver. Study note: these “perftool-testsuite_*” wrappers exist to preserve older multi-script organization under a single shell test entry point.
