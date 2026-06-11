# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_sh_mask.h

Source group: `group-001487-47fae033f461`
Grouped report: `Docs/researches/groups/group-001487-47fae033f461_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_sh_mask.h`
Purpose: versioned bitfield dictionary for LSDMA 7.0.0 registers. It is an ABI-facing hardware description header: every register field is exposed as `__SHIFT` and `__MASK` macros for driver code that packs, extracts, and tests register values.

Important symbols/configuration: the file is broad, covering firmware (`LSDMA_UCODE_*`, checksum), engine control/status (`LSDMA_CNTL`, `LSDMA_STATUS*`, `LSDMA_FREEZE`, `LSDMA_INT_CNTL`, `LSDMA_EXCEPTION_STATUS`), VM/TLB plumbing (`LSDMA_UTCL1_*`, XNACK, invalidate, timeout, page config), PIO copy path (`LSDMA_PIO_*`), performance/ECC/debug (`LSDMA_PERFCNT_*`, `LSDMA_ECC_CNTL`, `LSDMA_ERROR_LOG`, `LSDMA_EDC_COUNTER*`), and two queue contexts (`LSDMA_QUEUE0_*`, `LSDMA_QUEUE1_*`) with ring buffer, IB, doorbell, CSA, preemption, watermark, and mid-command state. Queue0/Queue1 definitions are structurally parallel, which is a good clue for how higher-level queue programming is expected to scale.

Dependencies: this header is only field metadata; it depends on companion offset/address headers and MMIO register access helpers elsewhere in the AMDGPU stack. The macros are designed to be consumed by common bitfield helpers or open-coded shift/mask operations.

Integration role: central low-level contract between the driver and LSDMA 7.0.0 hardware. Any queue setup, doorbell programming, fault handling, PIO copy, power gating, or status polling logic for this IP version will rely on these constants.

Risks: highly version-sensitive and likely generated, so accidental reuse with a different LSDMA revision is dangerous. Reserved-bit fields are common; writing whole words instead of field-updating can corrupt undocumented behavior. Several fields encode aligned addresses via shifted masks (`*_ADDR_LO`, `*_OFFSET`), so forgetting the implicit alignment will produce bad programming. The PIO/queue/control blocks are dense enough that similar names across queue0/queue1 invite copy/paste mistakes.

Study notes: read this by subsystem rather than top-to-bottom. The most actionable clusters are `LSDMA_STATUS*` for observability, `LSDMA_QUEUE[01]_*` for submission flow, `LSDMA_UTCL1_*` for VM fault/XNACK behavior, and `LSDMA_PIO_*` for direct programmed copies. Comparing the 7.0.0 PIO block here against 7.1.0 immediately shows where later silicon changed semantics.
