# Research: sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx_cec.h

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx_cec.h`
Small interface header defining the callback contract between the main HDMI RX driver and the CEC layer. It provides `hdmirx_cec_ops`, constructor input `hdmirx_cec_data`, runtime state `hdmirx_cec`, and the register/unregister prototypes. Integration role is straightforward: it keeps the CEC implementation decoupled from the large capture driver while still sharing the same MMIO space.
