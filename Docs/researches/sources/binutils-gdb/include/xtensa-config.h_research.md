# Research: sources/binutils-gdb/include/xtensa-config.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/xtensa-config.h`
- Purpose: fixed compile-time Xtensa HAL configuration for one default target profile.
- Important symbols: many `XCHAL_*`/`XSHAL_*` macros describing ISA features, cache sizes, MMU/debug availability, instruction size, and ABI choice.
- Integration role: consumers can compile against a concrete target without runtime configuration, using the same macro names as the Xtensa HAL.
- Dependencies: none beyond preprocessor; values are hard-coded here.
- Risks/study notes: this is static and target-specific. It is easy for it to diverge from actual hardware/plugin configs, which is exactly what `xtensa-dynconfig.h` seems designed to avoid.
