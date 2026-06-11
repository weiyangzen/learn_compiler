# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/poe_siginfo.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/poe_siginfo.c`
- Purpose/role: validates presence and value capture of `POR_EL0`/POE state in signal frames.
- Key symbols/deps/risks: `get_por_el0()` reads `S3_3_C10_C2_4`; `poe_present()` checks `HWCAP2_POE`, locates `POE_MAGIC`, and compares saved vs live register values. Integration mirrors the FPMR/TPIDR2 siginfo-style tests.
