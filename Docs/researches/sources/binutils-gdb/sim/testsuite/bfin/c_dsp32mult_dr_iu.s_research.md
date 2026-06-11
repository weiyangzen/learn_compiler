# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_iu.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_iu.s`
**Purpose:** Covers `(IU)` direct-register multiply behavior with small and mixed-magnitude inputs. **Symbols/config:** Inputs are chosen to keep more visible unsigned-style numeric structure; every multiply uses `(IU)`, and later “mix order” blocks deliberately cascade results through multiple registers. **Deps/integration:** Mode-specific arithmetic regression. **Risks/study notes:** More sensitive than the saturated files to exact low-level math because many outputs stay non-extremal.
