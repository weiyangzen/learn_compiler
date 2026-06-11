# Research: sources/bpf-next/tools/testing/selftests/memory-hotplug/Makefile

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memory-hotplug/Makefile`
Purpose: register memory hotplug shell test and a manual full-test target.

Important symbols/configuration: `TEST_PROGS := mem-on-off-test.sh`; `run_full_test` invokes script with `-r 10`.

Dependencies: `../lib.mk`, bash.

Integration role: shell-only selftest packaging for memory online/offline coverage.

Risks: `clean:` is empty; full-test target bypasses kselftest harness conventions and prints its own `[PASS]/[FAIL]`.

Study notes: default test scope for packaged runs is delegated to script defaults.
