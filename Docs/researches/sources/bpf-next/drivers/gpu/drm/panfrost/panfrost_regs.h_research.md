# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_regs.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_regs.h`
- Purpose: register map and bitfield definitions for Panfrost GPU, job, and MMU blocks, plus `gpu_read/gpu_write` access macros.
- Important symbols/config: perf-counter registers (`GPU_PERFCNT_BASE_*`, `GPU_PERFCNT_CFG`, `GPU_PRFCNT_*_EN`), interrupt bits including `GPU_IRQ_PERFCNT_SAMPLE_COMPLETED` / `GPU_IRQ_CLEAN_CACHES_COMPLETED`, command opcodes such as `GPU_CMD_PERFCNT_SAMPLE`, `GPU_CMD_CLEAN_CACHES`, and extensive MMU/job-slot address macros.
- Dependencies/integration: foundational header consumed by many Panfrost units; perf-counter code directly relies on the perf-related offsets and IRQ bits defined here.
- Risks/study notes: this file mixes multiple hardware generations/features in one namespace, so callers must gate usage with feature checks; access macros are raw MMIO and carry no ordering/locking on their own.
