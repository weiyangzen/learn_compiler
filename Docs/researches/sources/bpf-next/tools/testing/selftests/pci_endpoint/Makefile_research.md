# Research: sources/bpf-next/tools/testing/selftests/pci_endpoint/Makefile

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pci_endpoint/Makefile`
Purpose: build rule for the PCI endpoint selftest harness binary. Important configuration: `CFLAGS += -O2 -Wl,-no-as-needed -Wall $(KHDR_INCLUDES)`, `LDFLAGS += -lrt -lpthread -lm`, and `TEST_GEN_PROGS = pci_endpoint_test`. Dependencies/integration: includes `../lib.mk` and assumes kernel UAPI headers are available via `KHDR_INCLUDES`. Risks/study notes: minimal file; the interesting ABI surface lives in `pcitest.h` and the test source.
