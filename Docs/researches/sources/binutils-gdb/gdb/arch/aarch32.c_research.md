# Research: sources/binutils-gdb/gdb/arch/aarch32.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch32.c`
- Purpose: builds an AArch32 target description by composing generated feature fragments.
- Important symbols: `aarch32_create_target_description(bool tls)`, `create_feature_arm_arm_core`, `create_feature_arm_arm_vfpv3`, optional `create_feature_arm_arm_tls`, blank `"org.gnu.gdb.arm.neon"` feature creation.
- Dependencies/integration: includes generated XML-derived feature C files; integrates with target-description consumers rather than full `gdbarch` logic.
- Risks: NEON is represented as an empty feature here, so consumers must not assume register materialization from its presence alone.
- Study notes: this is a minimal descriptor builder, not an instruction/ABI implementation.
