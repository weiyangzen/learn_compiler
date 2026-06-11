# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.c`
- Purpose: VBIF hardware driver for outstanding transaction limits, halt control, QoS remap, memory type, error clearing, and write-gather enable.
- Important symbols: `dpu_hw_set_limit_conf()` and `dpu_hw_get_limit_conf()` pack 8-bit per-XIN limits into grouped registers; `dpu_hw_set_qos_remap()` updates both RP and level remap tables; `dpu_hw_clear_errors()` reads pending/source error latches then clears combined bits.
- Dependencies: catalog feature bit `DPU_VBIF_QOS_REMAP`, register helpers, and `MAX_XIN_COUNT` from catalog headers.
- Integration role: instantiated by `dpu_kms_hw_init()` and later driven indirectly by plane/VBIF policy code (`dpu_vbif_*` helpers).
- Risks/study notes: `dpu_hw_vbif_init()` sets `blk_addr = addr` directly rather than `addr + cfg->base`, so caller must pass the VBIF base-mapped window already aligned; `set_mem_type()` supports only 16 XIN bitfields across two registers.
