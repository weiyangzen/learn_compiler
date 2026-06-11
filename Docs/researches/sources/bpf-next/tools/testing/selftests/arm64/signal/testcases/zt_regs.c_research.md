# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/zt_regs.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/zt_regs.c`
- Purpose/role: validates presence and zeroed payload of ZT register data when ZA is enabled.
- Key symbols/deps/risks: `enable_za()` enters ZA mode; `zt_regs_run()` locates `ZT_MAGIC`, requires `nregs > 0`, allocates a zero buffer of `ZT_SIG_REGS_SIZE(nregs)`, and compares payload bytes. Study note: unlike the ZA tests, this one dynamically sizes its zero buffer from the captured record.
