# Research: sources/bpf-next/tools/testing/selftests/firmware/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/firmware/Makefile`
Purpose: build/install rules for firmware-loading selftests.

Important symbols/configuration: `TEST_PROGS := fw_run_tests.sh`; helper scripts as `TEST_FILES`; C helper binary `fw_namespace` as `TEST_GEN_FILES`.

Dependencies: `../lib.mk`.

Integration role: combines shell-driven test orchestration with one compiled namespace helper.

Risks: shell scripts assume a specific kernel test module/sysfs environment more than build complexity.

Study notes: only `fw_namespace` is compiled; everything else is harness shell.
