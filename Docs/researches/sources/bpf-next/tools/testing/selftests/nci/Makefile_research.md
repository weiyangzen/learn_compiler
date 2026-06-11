# Research: sources/bpf-next/tools/testing/selftests/nci/Makefile

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/nci/Makefile`
Build glue for the NCI selftest. `TEST_GEN_PROGS := nci_dev` registers one compiled test binary, `CFLAGS` forces warnings and `-Wl,-no-as-needed`, and `LDFLAGS += -lpthread` matches the test’s thread-based device emulation. It depends on `../lib.mk` for kselftest build rules; ABI-wise this is only a harness entrypoint, but linker flag choices matter because the test uses pthreads and generic-netlink symbols indirectly.
