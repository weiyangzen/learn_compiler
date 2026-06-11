# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4al-dsp.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4al-dsp.s`
Generated ISA coverage file for `sh4al-dsp`, focused on SH DSP extensions layered on SH4A-noFPU. Key content is the `sh4al_dsp` label and many DSP-specific op families: control (`clrdmxy`, `setdmx`, `setdmy`, `ldrc`), dual-memory moves (`movx.*`, `movy.*`, `movs.*`), parallel packed ops (`padd`, `psub`, `pmuls`, `pabs`, `prnd`, etc.), plus DSP registers (`A0`, `X0`, `Y1`, `DSR`, `MOD`, `RE`, `RS`). Integration is again generator-driven from opcode metadata, so the file is an oracle for assembler/linker acceptance of binary-tooling-relevant DSP encodings. Risk/study: the packed-instruction comments are the real spec surface here; mismatches usually come from opcode table evolution, not local test intent.
