# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-params.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-params.c`
Implements the metadata output node that accepts ISP parameter buffers from userspace, validates them, copies them into private scratch storage, and applies them to the config context on frame boundaries. Important symbols are `union mali_c55_params_block`, the per-block handlers (`mali_c55_params_sensor_offs`, `*_aexp_*`, `*_awb_*`, `*_lsc_*`), `mali_c55_params_write_config()`, and `mali_c55_params_init_isp_config()`. It depends on the V4L2 ISP parameter-buffer ABI, the context register API, runtime PM, and the ISP frame-start flow in `core.c`. Risks/study notes: correctness depends on the external `v4l2_isp_params_validate_buffer()` helpers; one function computes but never writes the final `val`/`addr` for the last histogram-weight entry, which looks like a bug or truncation; and defaults intentionally bypass many ISP blocks unless explicitly configured.
