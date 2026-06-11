# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expadj_r.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expadj_r.s`
Purpose: Tests full-register `EXPADJ( Rn , Rm.L )`, rather than just high- or low-half sources. Important symbols: full-register source form, low-half destination writes, and scenario blocks spanning neutral, saturating-looking, and high-bit-set inputs. Dependencies/integration: extends the exponent-adjust suite from lane forms to the full-register instruction encoding. Risks/study notes: expected results often preserve the upper 16 bits and rewrite only the low half, so emulator implementations must get both source interpretation and destination masking right.
