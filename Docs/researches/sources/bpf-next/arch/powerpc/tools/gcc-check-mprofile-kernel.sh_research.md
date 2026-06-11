# Research: sources/bpf-next/arch/powerpc/tools/gcc-check-mprofile-kernel.sh

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/gcc-check-mprofile-kernel.sh`
- Purpose: compiler feature probe for `-mprofile-kernel` and the interaction with `notrace`.
- Important symbols/config: forces `-m64 -mabi=elfv2`, tests that `_mcount` is emitted for normal code and suppressed for `notrace` code.
- Dependencies: provided compiler command plus `grep`.
- Integration role: validates that the architecture can rely on GCC’s profiling mode for tracing/instrumentation.
- Risks: like the other probe scripts, this is brittle against textual assembly changes.
- Study notes: the negative test for `notrace` is the key contract check.
