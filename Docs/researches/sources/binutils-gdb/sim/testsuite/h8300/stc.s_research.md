# Research: sources/binutils-gdb/sim/testsuite/h8300/stc.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/stc.s`
- Purpose: verifies `stc` stores from control registers (`ccr`, `exr`, H8SX `sbr`/`vbr`) into registers and memory via multiple addressing forms.
- Important symbols/configuration: twelve `byte_dest*` slots record memory writes; `sim_cpu` gates `exr` availability on `h8300s`/`h8sx` and `sbr`/`vbr` on `h8sx`. `check_results` consolidates post-store validation.
- Dependencies/integration: paired conceptually with `ldc`; depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) for setup and assertions. This is both assembler syntax coverage and simulator privileged-register movement coverage.
- Risks: some comments are inconsistent (`postinc dest` for `@er1`, `disp16 dest` on a `disp32` case). `stc exr, @er1, exr` syntax is unusual and worth checking against assembler grammar if failures appear.
- Study notes: a good map of H8 control-register accessibility by CPU generation and by addressing mode.
