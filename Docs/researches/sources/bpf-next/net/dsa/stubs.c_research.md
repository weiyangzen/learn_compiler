# Research: sources/bpf-next/net/dsa/stubs.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/stubs.c`
- Purpose: exports a global indirection table for DSA functionality needed by code that may be built-in while DSA is modular.
- Important symbols: `const struct dsa_stubs *dsa_stubs`.
- Dependencies/integration: paired with `dsa_register_stubs()` / `dsa_unregister_stubs()` in `dsa.c`.
- Risks/study notes: behavior depends entirely on runtime initialization; callers must tolerate `dsa_stubs == NULL`.
