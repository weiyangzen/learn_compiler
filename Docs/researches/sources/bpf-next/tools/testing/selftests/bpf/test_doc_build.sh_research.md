# Research: sources/bpf-next/tools/testing/selftests/bpf/test_doc_build.sh

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_doc_build.sh`
- **Purpose:** Shell selftest ensuring documentation targets under the BPF selftests subtree build and clean successfully.
- **Key symbols/config:** Runs `make -C ... docs` and `docs-clean`.
- **Dependencies/integration/risk notes:** Uses script-relative path resolution to reach kernel root; skips if the expected Makefile is absent.
