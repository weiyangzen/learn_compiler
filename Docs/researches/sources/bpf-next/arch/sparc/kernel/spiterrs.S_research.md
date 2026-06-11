# Research: sources/bpf-next/arch/sparc/kernel/spiterrs.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/spiterrs.S`
- Purpose: trap-entry assembly for Spitfire error conditions: access errors, correctable ECC traps, and instruction/data access exceptions at TL0/TL1.
- Important symbols: `__spitfire_access_error`, `__spitfire_cee_trap`, `__spitfire_*_access_exception[_tl1]`, ASIs for `AFSR/AFAR/UDB*`, and trap exits `etrap`, `etraptl1`, `rtrap`.
- Dependencies: SPARC privileged registers (`%tt`, `%tl`, `%pil`), chipset error registers, and C handlers like `spitfire_access_error()` / `spitfire_data_access_exception_*()`.
- Integration role: latches hardware error state, clears sticky bits, raises PIL/enters trap framing, then hands decoded state to C for logging/recovery.
- Risks/study: ordering is critical to avoid recursive traps or RED-state transitions; comments document distinct UE vs CE handling and dual-UDB behavior on UltraSPARC-I/II.
