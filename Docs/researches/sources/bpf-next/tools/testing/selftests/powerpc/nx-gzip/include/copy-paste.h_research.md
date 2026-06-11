# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/copy-paste.h

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/copy-paste.h`
Defines raw PowerPC VAS `copy`/`paste` instruction encodings and inline wrappers `vas_copy()`/`vas_paste()` that return CR0 status. It is ABI/tooling critical because the accelerator interface is expressed through literal opcodes rather than kernel syscalls.
