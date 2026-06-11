# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-maskable-merged.inc

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-maskable-merged.inc`
Assembler include that emits one merged `.note.gnu.property` record with AArch64 feature bits BTI/PAC/GCS, masking bits via `__mask_property_*`. Key constants are `GNU_PROPERTY_AARCH64_FEATURE_1_AND` and the three feature-bit masks. Integration role is reusable test payload for merged-note emission. Risk/study: exact note layout/alignment is ABI-sensitive.
