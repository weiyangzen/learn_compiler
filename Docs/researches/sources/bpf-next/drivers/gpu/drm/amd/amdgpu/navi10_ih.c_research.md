# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_ih.c

Source group: `group-001353-7a7edc66ed29`
Grouped report: `Docs/researches/groups/group-001353-7a7edc66ed29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_ih.c`
- Purpose: full Interrupt Handler (IH) IP block implementation for Navi10-class hardware. It initializes ring register offsets, allocates and enables IH rings, manages ring read/write pointers, handles overflow/rearm cases, exposes self-IRQ processing, and plugs into the AMDGPU IP-block lifecycle.
- Important symbols: `navi10_ih_init_register_offset()` maps ring register addresses into `adev->irq.{ih,ih1,ih2}.ih_regs`; `force_update_wptr_for_self_int()` programs self-interrupt write-pointer flush behavior for newer OSSSYS revisions; `navi10_ih_enable_ring()` and `navi10_ih_toggle_ring_interrupts()` perform hardware ring bring-up/teardown; `navi10_ih_get_wptr()` handles overflow detection and recovery; `navi10_ih_set_rptr()` writes rptr through doorbells or MMIO; `navi10_ih_ip_block` and `navi10_ih_funcs` register the implementation with core AMDGPU.
- Dependencies/configuration: depends on AMDGPU IH infrastructure, OSSSYS register headers, PSP indirect register programming for SR-IOV VFs, NBIO callbacks (`ih_control`, `ih_doorbell_range`), PCI bus mastering, and workqueues for ring1/ring2 self-interrupt processing. `sw_init` chooses bus vs GPU virtual addresses based on APU status and firmware load type.
- Integration role: this is the Navi10 `AMD_IP_BLOCK_TYPE_IH` backend. It is the low-level interrupt transport used by the wider driver, including virtualization-specific cases where register programming must go through PSP.
- Risks: `ih1` and `ih2` are explicitly initialized with `ring_size = 0` here, so ring1/ring2 logic exists but is dormant unless configured elsewhere; overflow handling intentionally skips ahead by 32 entries, which recovers progress at the cost of potentially dropped IVs; `is_idle`, `wait_for_idle`, and `soft_reset` are stubs/TODOs; rearm logic is heuristic and capped by `MAX_REARM_RETRY`.
- Study notes: ring0 is special in several places: it alone gets `ENABLE_INTR`, writeback address programming, and normal WPTR writeback use. For some IP revisions, GPA enable is programmed through `mmIH_CHICKEN_Sienna_Cichlid` rather than the default `mmIH_CHICKEN`.
