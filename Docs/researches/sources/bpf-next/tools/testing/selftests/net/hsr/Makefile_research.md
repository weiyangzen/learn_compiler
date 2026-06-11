# Research: sources/bpf-next/tools/testing/selftests/net/hsr/Makefile

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/hsr/Makefile`
Purpose: Declares the HSR/PRP selftest shell programs and shared helper file for kselftest build/run integration.

Important symbols/configuration: `TEST_PROGS` lists `hsr_ping.sh`, `hsr_redbox.sh`, `link_faults.sh`, and `prp_ping.sh`. `TEST_FILES += hsr_common.sh`. Includes the common harness `../../lib.mk`.

Dependencies: kselftest make infrastructure in `lib.mk`.

Integration role: Makes the HSR directory consumable by the kernel selftests framework.

Risks: None in logic; it is purely declarative.

Study notes: `hsr_common.sh` is shipped as a support file, not an executable test entry.
