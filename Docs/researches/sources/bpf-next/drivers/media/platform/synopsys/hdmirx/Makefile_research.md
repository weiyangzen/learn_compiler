# Research: sources/bpf-next/drivers/media/platform/synopsys/hdmirx/Makefile

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/synopsys/hdmirx/Makefile`
Build glue only: `synopsys-hdmirx-objs := snps_hdmirx.o snps_hdmirx_cec.o`, producing `synopsys-hdmirx.o` when `CONFIG_VIDEO_SYNOPSYS_HDMIRX` is enabled. Integration point is that CEC support is compiled into the same module, not split into a separate Kconfig target.
