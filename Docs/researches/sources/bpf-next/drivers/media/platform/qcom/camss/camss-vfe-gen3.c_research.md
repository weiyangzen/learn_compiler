# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen3.c

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen3.c`
Purpose: Minimal Gen3 VFE backend for newer Qualcomm CAMSS generations, mostly for RDI-style write-master setup and generic integration.

Important symbols/configuration:
- `IS_VFE_690`, `BUS_REG_BASE_*`, `RDI_WM_*` encode register layout differences for `CAMSS_8775P`/`CAMSS_8300` versus “780” layout and lite/full VFE variants.
- Register macros define the Gen3 bus WM programming model, especially image address, frame increment, default width/stride, framedrop, IRQ subsample, and MMU prefetch.
- `vfe_wm_start()`, `vfe_wm_stop()`, `vfe_wm_update()` are the concrete DMA programming hooks.
- `vfe_reg_update()` delegates to `camss_reg_update()` using `line_id` as `port_id`.
- `vfe_video_ops_gen3` uses generic `vfe_queue_buffer_v2` / `vfe_flush_buffers`.
- `vfe_ops_gen3` binds these hooks into the generic `struct vfe_hw_ops`.

Dependencies:
- Depends on generic Gen2/Gen3 buffer flow in `camss-vfe.c`, plus external CSID register-update plumbing via `camss_reg_update`.
- Uses `vfe_is_lite()` from generic VFE code.

Integration role:
- Supplies the hardware-specific half of the generic v2 buffer model (`vfe_enable_v2`, `vfe_buf_done`, etc.).
- Newer SoC resource tables in `camss.c` select this backend.

Risks:
- ISR and halt are effectively stubs: `vfe_isr()` returns handled without reading hardware, and `vfe_halt()` relies on disable/reset elsewhere.
- Address programming differs by generation (`addr` vs `addr >> 8`); wrong SoC classification would corrupt DMA addresses.
- `vfe_global_reset()` just completes reset via `vfe_isr_reset_ack()` rather than driving hardware.

Study notes:
- This file is intentionally thin; most streaming state is centralized in generic `camss-vfe.c`.
- Compare with Gen1 file to see the architectural shift from ping/pong/stateful WM logic to a simpler “queue/update/reset” model.
