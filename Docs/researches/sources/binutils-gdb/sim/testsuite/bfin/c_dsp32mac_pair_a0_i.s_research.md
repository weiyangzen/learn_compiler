# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_i.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_i.s`
**Purpose:** Variant of the `pair_a0` MAC coverage using the `(IS)` form throughout. **Symbols/config:** Same paired `A1`/`A0` update structure as the base file, but every `A0` assignment path is emitted with `(IS)` and later blocks combine `(M)` with `(IS)`. **Deps/integration:** Simulator regression for a specific opcode variant under `# mach: bfin`. **Risks/study notes:** Useful for comparing against `pair_a0.s` and `_m/_is/_s/_u` siblings to isolate modifier effects.
