# Research: sources/bpf-next/scripts/ld-version.sh

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/ld-version.sh`
Purpose: normalize linker version detection and enforce minimum supported versions. Key symbols/functions: `get_canonical_version()`, GNU ld/BFD vs gold vs LLD detection, call to `min-tool-version.sh`, and final `echo $name $cversion`. Dependencies: linker `--version` output format, sibling `min-tool-version.sh`, shell arithmetic. Integration role: build-time capability gate used by Kbuild to reject unsupported linkers and encode version numerically. Risks/study notes: parser is line/word-format sensitive; gold is hard-rejected, and LLD detection scans for the `LLD` token rather than strict positional parsing.
