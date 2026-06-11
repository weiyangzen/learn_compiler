# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/Makefile

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/Makefile`
Purpose: build/registration file for netfilter selftests, declaring shell test programs, generated host binaries, extended tests, and extra includes/files. Important configuration is `pkg-config` discovery of `libmnl`, `TEST_PROGS`, `TEST_GEN_FILES`, and per-target `CFLAGS`/`LDLIBS` augmentation for `nf_queue` and `conntrack_dump_flush`. Dependencies: `../../lib.mk`, `libmnl`, pthreads for `udpclash`. Study note: this is the integration point that decides which scripts are run as test executables versus helper artifacts.
