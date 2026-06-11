# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nx_dbg.h

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nx_dbg.h`
Debug/logging support for NX gzip code: declares global tracing flags, a global `pthread_mutex_t mutex_log`, and macros `prt_*`, `hw_trace`, `sw_trace` that serialize writes to `nx_gzip_log`. Study note: the header defines a non-`extern` mutex, so include discipline matters to avoid multiple-definition problems if compiled into multiple translation units.
