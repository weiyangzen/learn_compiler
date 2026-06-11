# Research: sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-cpu.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-cpu.c`
- Purpose: NXP CPU vendor protocol for CPU start/stop, reset vector programming, and status queries.
- Important symbols: command enum `SCMI_IMX_CPU_*`, `struct scmi_imx_cpu_info`, reset-vector flags, `scmi_imx_cpu_validate_cpuid()`, protocol ops `scmi_imx_cpu_proto_ops`, and init-time attribute probing/logging.
- Dependencies/integration/risk/study notes: integrates as vendor-specific protocol module using generic xfer ops. Risks include likely incorrect use of `le32_encode_bits(1, CPU_VEC_FLAGS_START/BOOT/RESUME)` on single-bit constants that already represent masks, `SCMI_IMX_CPU_INFO_GET` requesting `rx_size=0` despite reading `t->rx.buf`, and `SCMI_IMX_CPU_ATTRIBUTES` also using `rx_size=0` before parsing a response.
