# Research: sources/bpf-next/lib/zlib_inflate/infutil.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/infutil.h`
- Workspace definition for kernel inflate, including optional colocated DFLTCC state and page-aligned working window.
- Key symbols are `struct inflate_workspace` and `WS(strm)`; the static assert enforces DFLTCC alignment constraints.
- Integration note: this header explains why `zlib_inflate_workspacesize()` is just `sizeof(struct inflate_workspace)`.
