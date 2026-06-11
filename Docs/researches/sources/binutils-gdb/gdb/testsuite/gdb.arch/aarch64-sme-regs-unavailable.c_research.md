# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-regs-unavailable.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-regs-unavailable.c`
Purpose: smaller SME testcase focused on cases where ZA contents should be unavailable rather than populated. Important symbols: the same VL/SVL `prctl` helpers, `test_id_to_vl/svl`, and two `dummy()` stop sites; `main` only iterates vector-length combinations from `ID_START..ID_END` and never enables ZA/SME state itself. Dependencies: Linux `getauxval`/`prctl` and SVE+SME hardware support. Integration role: lets the testsuite stop with various VL/SVL settings and verify GDB reports missing ZA state correctly. Risks/study notes: no explicit ZA setup is intentional; failures in `set_vl_size`/`set_svl_size` silently skip cases.
