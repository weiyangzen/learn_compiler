# Research: sources/binutils-gdb/gdb/testsuite/lib/aarch64-test-sme.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/lib/aarch64-test-sme.c`
Purpose: runtime feature probe for AArch64 SME and supported streaming vector lengths. Important symbols/config: `HWCAP2_SME`, `PR_SME_SET_VL`, `PR_SME_GET_VL`, `get_svl_size`, `set_svl_size`, `supported_svl[5]`, `SVL_MIN/MAX`. Dependencies/role: Linux/AArch64-specific use of `getauxval` and `prctl`; leaves discovered lengths in locals for debugger inspection at `/* stop here */`. Risks/study notes: `supported_svl[5]` matches the power-of-two scan from 16 to 256 bytes; changing scan range would require resizing.
