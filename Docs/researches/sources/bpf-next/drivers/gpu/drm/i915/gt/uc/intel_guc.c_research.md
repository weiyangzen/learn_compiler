# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc.c`
- Purpose/integration: Core GuC manager covering early/late init, interrupt plumbing, parameter-block construction, MMIO command transport, HuC auth, suspend handling, GuC-visible memory allocation, self-config KLV submission, crash/event handling, and status dumping.
- Key symbols/deps/risks: Important paths include `intel_guc_init_*()`, `intel_guc_send_mmio()`, `intel_guc_allocate_vma()/intel_guc_allocate_and_map_vma()`, `intel_guc_self_cfg32/64()`, and `intel_guc_write_barrier()`. This file is the hub joining firmware, CT, ADS, capture, submission, SLPC, and PM state; the main risks are protocol timing/ordering, forcewake/IRQ correctness, and heavy platform-specific feature/WA gating.
