# Research: sources/bpf-next/arch/arm64/include/asm/gcs.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/gcs.h`
Purpose: arm64 Guarded Control Stack helpers for kernel/user operations. Key symbols: `gcsb_dsync()`, `gcsstr()`, `gcsss1/gcsss2`, `task_gcs_el0_enabled()`, `gcs_set_el0_mode()`, `push_user_gcs()`, `pop_user_gcs()`. Depends on `CONFIG_ARM64_GCS`, uaccess helpers, task thread fields, and dedicated sysregs; integrates with task setup, signal/clone paths, and shadow-stack user-mode management. Risks/study: comments explicitly note that software `get/pop_user_gcs()` does not enforce the same page-permission checks hardware consumption would.
