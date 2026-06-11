# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_1.c

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_1.c`
- Purpose: IH 6.1 implementation, structurally very close to v6.0, with ring management, self-IV handling, and gating hooks.
- Important symbols/config: same lifecycle and helper structure as v6.0; notable addition in `ih_v6_1_early_init` is `amdgpu_irq_add_domain(adev)`; `sw_init` uses a larger hardcoded primary IH ring (`256 * 1024`) and `PAGE_SIZE` for `ih_soft`.
- Dependencies/integration: same core dependencies as v6.0 plus IRQ domain setup. Exposes `ih_v6_1_ip_block` and `ih_v6_1_funcs`.
- Risks: this version clears overflow unconditionally in `ih_v6_1_get_wptr`, unlike v6.0’s SR-IOV special-case `ih->overflow` bookkeeping; duplicated code across versions means fixes can easily diverge.
- Study notes: compare against `ih_v6_0.c` to spot deltas rather than rereading from scratch; the comments still reference IH_V6_0 in places, which suggests copy-forward maintenance.
