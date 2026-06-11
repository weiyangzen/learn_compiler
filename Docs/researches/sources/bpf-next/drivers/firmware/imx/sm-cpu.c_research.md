# Research: sources/bpf-next/drivers/firmware/imx/sm-cpu.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/sm-cpu.c`
Purpose: SCMI-based i.MX CPU management shim exporting simple global helper APIs. Important symbols are static cached `imx_cpu_ops`/`ph`, exported wrappers `scmi_imx_cpu_reset_vector_set()`, `scmi_imx_cpu_start()`, `scmi_imx_cpu_started()`, and SCMI driver probe. Dependencies: SCMI core and i.MX SCMI protocol ops. Integration role: binds once to the `SCMI_PROTOCOL_IMX_CPU` protocol and exposes convenience APIs to other kernel code. Risks/study notes: singleton global state means only one active protocol instance is supported.
