# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_2.c

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_2.c`
- Purpose: JPEG IP block driver for `5.0.2`, structurally close to `5.0.1` but stripped down: no SR-IOV startup path, no active RAS setup, and simpler ring/power management.
- Important symbols: `jpeg_v5_0_2_ip_block`, `jpeg_v5_0_2_dec_ring_vm_funcs`, `jpeg_v5_0_2_core_reg_offset()`, `jpeg_v5_0_2_ring_reset()`, `jpeg_reg_list_5_0_2`.
- Dependencies: same AMDGPU JPEG/ring/doorbell/soc15 infrastructure as `5.0.1`, plus reuse of `jpeg_v4_0_3` emit helpers and VCN 5.0 interrupt IDs.
- Integration role: configures up to 10 decode rings per JPEG instance, registers trap IRQs, exposes reset-mask sysfs support, and performs per-core stall reset on timeout.
- Risks: `jpeg_v5_0_2_is_idle()` and `jpeg_v5_0_2_wait_for_idle()` have the same `ret` initialization/`&=` issue as `5.0.1`. `ring->use_doorbell` is forced `false` in `sw_init`, yet doorbell index math is still populated. `jpeg_v5_0_2_dec_ring_vm_funcs` lacks a visible `.parse_cs` assignment unlike neighboring versions, which may be intentional but is a notable behavioral difference.
- Study notes: best read as a pared-back sibling of `5.0.1`; diffing them highlights which features are mandatory for a new JPEG ASIC revision versus optional platform features.
