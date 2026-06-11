# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/libvfio.mk

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/libvfio.mk`
Purpose: make fragment to build the reusable `libvfio` object set. Important config: enumerates common library sources plus x86-only driver backends (`ioat`, `dsa`), creates output directories under `$(OUTPUT)/libvfio`, adds `-I$(LIBVFIO_SRCDIR)/include`, and appends object directory cleanup. Integration role: shared compilation unit included by the top-level VFIO Makefile. Risks/study notes: `$(shell mkdir -p ...)` performs side effects during makefile parsing; that is convenient but not especially clean.
