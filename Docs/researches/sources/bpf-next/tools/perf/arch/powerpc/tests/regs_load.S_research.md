# Research: sources/bpf-next/tools/perf/arch/powerpc/tests/regs_load.S

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/tests/regs_load.S`
**Purpose:** Assembly helper that snapshots live PowerPC registers into a perf-formatted buffer. **Key symbols/config:** `perf_regs_load` stores GPR0-31 and selected control state (`NIP`, `LINK`, `XER`, `CTR`) using hard-coded offsets matching UAPI ptrace layout. **Dependencies/integration:** called by unwind tests. **Risks/study notes:** the “store NIP” path uses `mflr`, so the saved `NIP` is effectively the link register/call site rather than a true current instruction pointer; this is probably sufficient for tests but is worth remembering.
