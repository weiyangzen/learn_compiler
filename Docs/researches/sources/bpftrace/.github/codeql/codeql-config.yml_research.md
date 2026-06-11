# Research: sources/bpftrace/.github/codeql/codeql-config.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/codeql/codeql-config.yml`
- Purpose: CodeQL configuration exclusions.
- Important symbols/configuration: Ignores `tests/runtime/engine/cmake_vars.py` and vendored `libbpf`.
- Dependencies/integration: Referenced by the CodeQL workflow.
- Risks and study notes: Excluding `libbpf` avoids third-party noise but also skips findings there.
