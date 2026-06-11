# Research: sources/bpf-next/tools/testing/selftests/futex/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/Makefile`
Purpose: top-level futex selftest build/install/clean orchestration.

Important symbols/configuration: delegates to `functional` subdir, copies `run.sh` into per-output build dir, and overrides install/clean rules to recurse into subdirectories.

Dependencies: `../lib.mk`, `rsync`.

Integration role: packaging layer over the functional futex suite.

Risks: assumes `rsync` is available during builds/installs. No direct test binaries are declared here.

Study notes: good map of the suite structure: the visible subset only includes `functional`.
