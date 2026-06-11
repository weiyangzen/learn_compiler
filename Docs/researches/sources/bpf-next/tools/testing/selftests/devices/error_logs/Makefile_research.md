# Research: sources/bpf-next/tools/testing/selftests/devices/error_logs/Makefile

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/devices/error_logs/Makefile`
Minimal kselftest registration: `TEST_PROGS := test_device_error_logs.py`, then `include ../../lib.mk`. Integration role is only to have the Python log-scan test discovered and run by the selftests harness.
