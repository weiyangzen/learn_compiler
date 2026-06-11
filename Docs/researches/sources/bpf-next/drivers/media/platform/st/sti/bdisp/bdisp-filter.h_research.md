# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-filter.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-filter.h`
Defines filter-spec structs and two fixed RGB<->YUV conversion matrices used by the BDISP debug code and likely the scaler/color-conversion path. `struct bdisp_filter_h_spec` and `struct bdisp_filter_v_spec` encode min/max scale factors plus packed coefficient tables, while `bdisp_rgb_to_yuv[]` and `bdisp_yuv_to_rgb[]` are hard-coded 601 matrices. Integration role is data/ABI definition rather than logic; study note: these constants are referenced by `bdisp_dbg_dump_ivmx()` to identify known matrix setups.
