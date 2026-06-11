# Research: sources/bpf-next/tools/testing/selftests/bpf/test_bpftool_build.sh

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_bpftool_build.sh`
- **Purpose:** Shell selftest for multiple supported `bpftool` build entrypoints and output-directory modes.
- **Key symbols/config:** `make_and_clean`, `make_with_tmpdir`, `check`; skips unsupported `OUTPUT` cases with explanatory comments.
- **Dependencies/integration/risk notes:** Assumes script lives under `tools/testing/selftests/bpf/` and walks to kernel root. Important study point is build-matrix coverage across top-level kbuild, `tools/`, and direct `bpftool` subdir invocations, plus explicit documentation of unsupported `OUTPUT` propagation paths.
