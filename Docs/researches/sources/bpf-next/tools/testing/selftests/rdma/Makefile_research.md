# Research: sources/bpf-next/tools/testing/selftests/rdma/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rdma/Makefile`
Purpose: declares the RDMA shell tests to kselftest build/run infrastructure.

Important symbols/configuration: `TEST_PROGS` lists four RXE-focused shell scripts; `include ../lib.mk` delegates installation/run logic to the common kselftest framework.

Dependencies/integration: integrates these shell scripts into the standard selftests harness without compilation.

Risks: no capability checks here; each script must self-police root/module/network prerequisites.

Study notes: the whole visible RDMA subset is pure shell and targets RXE socket behavior around namespaces/devices.
