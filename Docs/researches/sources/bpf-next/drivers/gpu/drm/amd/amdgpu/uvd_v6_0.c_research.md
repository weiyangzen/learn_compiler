# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c`
- UVD 6.x backend adds optional UVD ENC support: `uvd_v6_0_enc_support`, two encoder rings, direct create/destroy test messages, VM-aware decode/encode ring funcs, and a fuller soft-reset pipeline with `check/pre/post_soft_reset`.
- Depends on `amdgpu_uvd_*`, VM/TLB helpers, HEVC encoder command constants, firmware version gating (`FW_1_130_16`), and legacy IRQ IDs `124/119/120`; `early_init` may disable the block via harvest fuse, while `set_ring_funcs` chooses physical vs VM decode submission based on ASIC family.
- Risks/study notes: interrupt-state programming remains TODO, IB/test messages contain opaque protocol words, and support matrix depends on both ASIC type and firmware version, so feature availability is easy to misread.
