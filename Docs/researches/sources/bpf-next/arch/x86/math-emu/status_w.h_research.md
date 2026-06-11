# Research: sources/bpf-next/arch/x86/math-emu/status_w.h

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/status_w.h`
Purpose: defines x87 status-word bit layout and compare-result encodings shared by C and assembly. Important symbols: `SW_*` bits, `COMP_*` compare codes, `status_word()`, `setcc()`, and `clear_C1()` with `PECULIAR_486` behavior. Dependencies/integration: used across compare, exception, env save/restore, and instruction emulation code. Risks: this header is part of the emulator’s ABI surface; changing bit values or helper semantics would desynchronize C and assembly and break architectural flag emulation.
