# Research: sources/bpf-next/tools/testing/selftests/cpu-hotplug/Makefile

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cpu-hotplug/Makefile`
Purpose: test manifest for CPU hotplug shell selftests. Important configuration: `TEST_PROGS := cpu-on-off-test.sh` plus a manual `run_full_test` convenience target. Dependencies: shared `lib.mk`, `/bin/bash`. Integration role: registers the shell script with kselftest while also offering an ad hoc “full test” invocation outside the framework. Risks: `run_full_test` prints pass/fail text itself and is separate from normal kselftest execution. Study notes: `all:` and `clean:` are effectively placeholders.
