# Research: sources/bpf-next/arch/parisc/math-emu/decode_exc.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/decode_exc.c`
- Purpose: decodes PA-RISC FPU exception state, optionally emulates unimplemented instructions via `fpudispatch`, then maps resulting conditions to Linux `SIGFPE`/`SIGILL` codes or clears/updates emulated status.
- Important symbols/deps: `decode_fpu`, exception register queue macros (`Excp_type`, `Excp_instr`, `Clear_excp_register`), `Is_tbit_set`, `UNIMPLEMENTEDEXCEPTION`, `UNDERFLOWEXCEPTION`, `OVERFLOWEXCEPTION`, `INVALIDEXCEPTION`, `DIVISIONBYZEROEXCEPTION`, and helpers like `sgl_denormalize`/`dbl_denormalize`. Risk/study notes: control flow is subtle because it intermixes hardware exception queue semantics with software replay; some comments are stale, and the visible `trap_counts` parameter is not meaningfully used by the shown macro.
