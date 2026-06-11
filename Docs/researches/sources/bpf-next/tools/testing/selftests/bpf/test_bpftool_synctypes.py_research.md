# Research: sources/bpf-next/tools/testing/selftests/bpf/test_bpftool_synctypes.py

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_bpftool_synctypes.py`
- **Purpose:** Verifies bpftool source/help/man/bash-completion stay synchronized with UAPI BPF enums and option lists.
- **Key symbols/config:** Parser classes (`BlockParser`, `ArrayParser`, `InlineListParser`) and extractor classes for source, headers, docs, and bash completion; `verify()` diffs sets and drives exit status.
- **Dependencies/integration/risk notes:** Reads files under kernel tree paths derived from environment or defaults. Behavior is regex/format dependent, so documentation or help text layout changes can break tests even without semantic drift; special-case normalization for deprecated cgroup storage map enums is built in.
