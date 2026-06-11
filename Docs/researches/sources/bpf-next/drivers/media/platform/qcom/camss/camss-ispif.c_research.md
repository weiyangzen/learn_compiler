# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-ispif.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-ispif.c`
- Purpose: ISPIF driver for older CAMSS generations, bridging CSID outputs into VFE PIX/RDI interfaces, with power management, reset sequencing, routing, IRQ handling, and V4L2 pad operations per ISPIF line.
- Important symbols: the `ISPIF_*` register block and interrupt masks; `ispif_isr_8x16()`/`ispif_isr_8x96()` for generation-specific IRQ topologies; `ispif_set_stream()` programs clock mux, CSID selection, CID masks, optional packing, and interface commands; `msm_ispif_subdev_init()` sizes line count and format tables by SoC version.
- Dependencies/integration: sits between CSID and VFE in the media graph; `ispif_link_setup()` learns upstream `csid_id` and downstream `vfe_id`/line type; uses CAMSS PM domains, clocks, completions, mutexes, and runtime PM.
- Risks/study notes: streaming hardcodes `vc = 0` and `cid = vc * 4`, so multi-VC/multi-DT use is not represented here; `ISPIF_VFE_m_RDI_INTF_n_PACK_CFG_0_CID_c_PLAIN(c)` uses the token `cid` rather than macro parameter `c`, making it scope-dependent and fragile; several configuration paths are version-gated with explicit SoC lists, so unsupported variants fail closed.
