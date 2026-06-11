# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-resizer.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-resizer.c`
- Purpose: Three V4L2 resizer subdevices downstream of the ISP core. They negotiate crop/compose/source formats, program crop/scale hardware, and forward stream enable/disable to the core.
- Important symbols/config: `c3_isp_rsz_fmts[]` allows raw 16-bit Bayer and `YUV10_1X30`. `c3_isp_rsz_pps_enable()` is the main scaler algorithm, deciding normal vs pre-scaling, tap count, 4:4:4-to-4:2:2 conversion, and phase-step programming. `c3_isp_rsz_start()` selects raw direct-from-MIPI vs core output path based on sink format and enables the corresponding `DISP` path.
- Dependencies/integration: Uses `c3-isp-regs.h` heavily for crop/PPS/programming and depends on core source pads `C3_ISP_CORE_PAD_SOURCE_VIDEO_{0,1,2}`. `c3_isp_rsz_enable_streams()` also primes params/stats blocks before asking the core to stream.
- Risks/study notes: `c3_isp_rsz_set_source_fmt()` assumes `rsz_find_format_by_code()` succeeds for the inherited sink code and dereferences without a null check. Selection logic aligns crop/compose sizes to even values, which can silently change user requests. Raw inputs skip PPS entirely and switch display input selection to MIPI output, so the resizer doubles as both scaler and raw-routing block.
