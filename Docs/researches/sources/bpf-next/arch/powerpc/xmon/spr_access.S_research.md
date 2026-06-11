# Research: sources/bpf-next/arch/powerpc/xmon/spr_access.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/powerpc/xmon/spr_access.S`
Purpose: implements generic runtime SPR read/write helpers that can access any SPR number by indirect branch through generated tables.

Important symbols/configuration: exported `xmon_mfspr()` and `xmon_mtspr()`; common dispatcher `xmon_mxspr`; `.Lmfspr_table` and `.Lmtspr_table` each emit 1024 `mfspr`/`mtspr` stubs via `.rept`.

Dependencies/integration: used by `xmon.c` `read_spr()`/`write_spr()` to safely probe arbitrary SPRs while fault-catching is active; depends on PowerPC assembly helpers from `ppc_asm.h`.

Risks: indexing masks SPR to 10 bits, so only 0..1023 are representable; relies on trapping invalid/unimplemented SPR accesses rather than prevalidation; table size is large but simple.

Study notes: this is a classic code-generation trick to bypass the immediate-operand requirement of `mfspr/mtspr`.
