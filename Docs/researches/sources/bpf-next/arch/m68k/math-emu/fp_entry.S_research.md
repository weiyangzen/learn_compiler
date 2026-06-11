# Research: sources/bpf-next/arch/m68k/math-emu/fp_entry.S

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_entry.S`
Trap entry for FPU emulation. `fpu_emu` saves state, fixes exception-frame PC differences on 040/060, calls `fp_scan`, and handles access-fault recovery (`fp_err_ua1/ua2`) and 68060 trace signaling; the file also provides helpers to get/put data and address registers out of the saved exception frame. Integration role is ABI-critical exception glue, with risks around exact stack-layout assumptions and CPU-specific frame handling.
