# Research: sources/binutils-gdb/sim/testsuite/mips/utils-fpu.inc

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/utils-fpu.inc`
- Purpose/config: shared MIPS FPU utility macros for enabling the FPU, loading literal FP values, and manipulating/checking FP condition codes via `cfc1/ctc1`. It treats raw encodings and condition-code bits explicitly.
- Key symbols/deps/integration/risks: `enable_fpu`, `ld_fp_*`, `clrset_fp_cc`, `get_fp_cc`, `ck_fp_cc`, `ckm_fp_cc` are the main entry points. This integrates with FPU suites by making control-state assertions reproducible; risk is direct CP0/CP1 state mutation and somewhat non-obvious bit packing for condition-code fields.
