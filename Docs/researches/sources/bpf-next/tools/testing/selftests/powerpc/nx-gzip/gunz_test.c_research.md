# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/gunz_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/gunz_test.c`
User-space sample decompressor for the NX gzip accelerator: it parses gzip headers manually, manages ring-buffered input/output FIFOs, builds direct/indirect DDE lists, resumes partial decompression using history/SFBT/SUBC metadata, and validates trailer CRC/ISIZE. Dependencies are `nxu.h`, `nx.h`, `crb.h`, the VAS handle from `gzip_vas.c`, and SIGSEGV fault handling; study risk is high complexity in resume/state-machine logic, especially around partial completion and page-fault retry paths.
