# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/Makefile

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/Makefile`
Purpose: declares the team-driver selftest scripts and shared shell includes for kselftest packaging. Important configuration: `TEST_PROGS` lists functional scripts; `TEST_INCLUDES` pulls in team and generic forwarding/net helper libraries; `include ../../../lib.mk` hooks into the common selftest build/run framework. Integration role: build manifest only; it determines which scripts are installed and what helper files are copied. Risks/study notes: all logic is in the scripts; missing include path updates would silently break runtime sourcing.
