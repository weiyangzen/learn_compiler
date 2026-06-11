# Research: sources/binutils-gdb/sim/testsuite/mips/utils-mdmx.inc

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/utils-mdmx.inc`
- Purpose/config: MDMX helper layer built on `utils-fpu.inc`. It enables MDMX (`Status.MX`) and provides load/check helpers for `.ob` vector-like data and accumulator triples.
- Key symbols/deps/integration/risks: `enable_mdmx`, `ld_ob`, `ck_ob`, `ld_acc_ob`, `ck_acc_ob` are the key macros. Integration role is specialized support for MDMX tests; risk is dependence on FR=1 FPU mode and on `wacl/wach/rac*` behavior, so failures may come from enablement or state-format issues rather than arithmetic itself.
