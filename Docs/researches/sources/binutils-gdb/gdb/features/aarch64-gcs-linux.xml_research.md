# Research: sources/binutils-gdb/gdb/features/aarch64-gcs-linux.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-gcs-linux.xml`
Purpose: XML source for Linux AArch64 guarded control stack feature flags. Important symbols/config: 64-bit `features_flags` with enable/write/push bits, two `system` registers. Dependencies/integration: input to generated C and remote target-description negotiation. Risks/study: Linux-specific suffix matters; this is separate from generic AArch64 GCS pointer state.
