# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-adapter/c3-mipi-adap.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-adapter/c3-mipi-adap.c`
- Purpose: V4L2 bridge subdevice for the C3 MIPI adapter block that reformats direct CSI input into the ISP-facing raw stream.
- Important symbols/config: Register addresses are encoded with submodule tags via `ADAP_REG_T/F/R()` and decoded by `c3_mipi_adap_update_bits()`. `c3_mipi_adap_cfg_top()`, `_cfg_frontend()`, `_cfg_rd0()`, `_cfg_pixel0()`, and `_cfg_alig()` program the full direct-mode data path. Supported formats are only RAW10/RAW12 Bayer variants via `c3_mipi_adap_formats[]`.
- Dependencies/integration: Asynchronous notifier links an upstream source to the adapter sink pad; on stream enable it runtime-resumes clocks, configures hardware from sink format, and then enables upstream streaming. Intended downstream consumer is the ISP core sink.
- Risks/study notes: `c3_mipi_adap_enable_streams()` ignores the return value of `pm_runtime_resume_and_get()`. `c3_mipi_adap_cfg_pixel0()` assumes `fmt->code` is supported and dereferences `pix` without a null check, relying on prior format negotiation. Hardcoded VS/HS VC selection and RAW packet enable mean no support for non-VC0 or YUV payloads in this implementation.
