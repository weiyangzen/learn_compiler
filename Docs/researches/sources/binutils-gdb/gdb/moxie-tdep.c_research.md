# Research: sources/binutils-gdb/gdb/moxie-tdep.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/moxie-tdep.c`
- Purpose: full Moxie architecture port covering frame layout, prologue analysis, software single-step, return-value ABI, unwind/base logic, reverse-execution recording, and `gdbarch` setup.
- Important symbols/config: `moxie_frame_cache`, `moxie_analyze_prologue`, `moxie_software_single_step`, `moxie_process_record`, `moxie_return_value`, `moxie_frame_unwind`, and `moxie_gdbarch_init`.
- Dependencies/integration: integrates with frame/unwind APIs, symbol/SAL lookups, `record-full`, overlay support, and register definitions from `moxie-tdep.h`.
- Risks/study notes: `moxie_process_record` is a large manual decoder and must stay instruction-accurate for reverse debugging. The `push` recording path appears suspicious: it derives the memory address from the encoded register value instead of SP, unlike the prologue decoder’s `push $sp $rN` interpretation.
- Study notes: single-step logic enumerates next PCs rather than emulating full execution; branch ambiguity is handled by planting breakpoints on both paths.
