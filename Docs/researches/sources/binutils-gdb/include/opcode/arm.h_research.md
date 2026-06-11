# Research: sources/binutils-gdb/include/opcode/arm.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/arm.h`
- Purpose: canonical ARM feature-bit vocabulary for assembler/disassembler support, covering ISA generations, extension sets, coprocessor/FPU capabilities, and composed architecture profiles.
- Important symbols: base bits `ARM_EXT_*`, `ARM_EXT2_*`, `ARM_EXT3_*`; composite architecture macros `ARM_AEXT_*`, `ARM_ARCH_*`; FPU feature bundles `FPU_VFP_*`, `FPU_ARCH_*`; `arm_feature_set` plus helpers such as `ARM_CPU_HAS_FEATURE`, `ARM_FSET_CPU_SUBSET`, `ARM_MERGE_FEATURE_SETS`.
- Dependencies/configuration: this is a macro-heavy header with no includes; it is intended to be consumed by other ARM opcode/feature tables. Features are split across `core[3]` and `coproc` because one word was insufficient.
- Integration role: the rest of the ARM opcode machinery can test one normalized `arm_feature_set` instead of hardcoding ISA/version logic everywhere. It also encodes compatibility relationships, e.g. v8/v9 or VFP/Neon bundles.
- Risks: correctness depends on keeping composite macros internally consistent; many are intersections/unions with explicit masks, so a wrong bit quietly changes availability. `ARM_ARCH_UNKNOWN`/`ARM_ANY` intentionally exclude MVE bits, which is subtle and easy to misread as “all features”.
- Study notes: the useful mental model is “primitive bits first, composed architectures second, runtime tests last.” If debugging why an instruction is accepted or rejected, expand the relevant `ARM_ARCH_*` macro and inspect the resulting `arm_feature_set`.
