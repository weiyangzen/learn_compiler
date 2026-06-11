# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_ln_s.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_ln_s.s`
Purpose: Saturating variant of the previous test, verifying `ASHIFT ... (S)` on negative halfword data. Important symbols/configuration: same register-lane matrix as `ahalf_ln`, but every operation uses `(S)` to demand saturation, and expected results differ where non-saturating behavior would wrap or clear bits. Dependencies/integration: same `testutils.inc` harness, used to separate saturation semantics from plain arithmetic shift semantics in the simulator. Risks/study notes: many expectations differ subtly from non-`(S)` mode and several checks are commented out, which suggests historically unstable modeling of saturation edges and sign-preserving saturation to `0x8000`/`0x80000000`.
