# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nx.h

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nx.h`
Small public-facing API header for NX functions: names `NX_FUNC_COMP_842`/`NX_FUNC_COMP_GZIP`, defines `struct nx842_func_args` and `struct nxbuf_t`, and declares `nx_function_begin/function/end`. It is a thin abstraction layer; behavior is implemented elsewhere.
