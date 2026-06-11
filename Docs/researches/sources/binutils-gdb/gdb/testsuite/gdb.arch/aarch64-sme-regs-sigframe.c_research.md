# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-regs-sigframe.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-regs-sigframe.c`
Purpose: Linux/AArch64 GDB testcase for SME/SVE signal-frame register recovery. Important symbols: fallback `HWCAP_*`/`PR_*` macros, raw-opcode helpers `enable_za/disable_za/enable_sm/disable_sm`, state initializers for FPSIMD/ZA/ZT0/SVE, `enable_states`, and ID mapping helpers `test_id_to_state/vl/svl`; `main` iterates harness-provided `ID_START..ID_END`, sets VL/SVL with `prctl`, stops at `dummy()`, executes an illegal instruction, and waits for `SIGILL` delivery via `handler`. Dependencies: Linux `getauxval`, `prctl`, `signal`, and hardware/kernel support for SVE+SME (optionally SME2/SME2p1 for `ZT0`). Integration role: generate many state/VL/SVL combinations so GDB can inspect pre-signal state and unwind signal frames. Risks/study notes: hardcoded opcodes are architecture-specific; busy-wait on global `count` assumes signal delivery works; `get_svl_size` masks with `PR_SVE_VL_LEN_MASK` rather than the SME alias, though both are defined equivalently here.
