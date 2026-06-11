# Research: sources/binutils-gdb/sim/testsuite/sh/bandor.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/bandor.s`
Purpose: checks DSP-era SH `band.b`/`bor.b` bit-memory ops and T-bit results across multiple byte offsets. Important configuration is `# mach: all` with optional `-dsp`; the test relies on `sett`, `bf8k`, and `assertreg`. Risk: it validates success/failure through control flow, so debugging a failure requires mapping specific offset/bit combinations back to the long sequence.
