# Research: sources/binutils-gdb/gdb/features/aarch64-gcs-linux.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-gcs-linux.c`
Purpose: generated builder for Linux-specific AArch64 GCS/shadow-stack feature flags. Important symbols/config: `features_flags`, registers `gcs_features_enabled` and `gcs_features_locked`, grouped as `system`. Dependencies/integration: extends AArch64 descriptions when Linux exposes GCS control state. Risks/study: names mirror `PR_SHADOW_STACK_*` constants, so ABI mismatches would directly confuse debugger presentation.
