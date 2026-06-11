# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/Makefile

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/Makefile`
Builds two generated NX gzip sample binaries plus a shell test, with `-O3 -m64` and local include paths into `include/` and `../include/`, and reuses `gzip_vas.c`/`../utils.c` for both binaries. The configuration is important because these samples are ABI- and alignment-sensitive.
