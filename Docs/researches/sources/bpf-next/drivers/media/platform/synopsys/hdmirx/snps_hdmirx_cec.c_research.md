# Research: sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx_cec.c

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx_cec.c`
CEC shim layered on top of the HDMI RX register block, exposing a `cec_adapter` and wiring TX/RX IRQ handling to the media CEC core. Core symbols are `hdmirx_cec`, `hdmirx_cec_ops`, adapter callbacks for log address/transmit/enable, and the split hardirq/thread handlers that translate controller status bits into `cec_transmit_attempt_done()` and `cec_received_msg()`. It depends on register access callbacks supplied by the main driver and the register definitions from `snps_hdmirx.h`. Risks: transmit path ignores `attempts` and only partially documents `signal_free_time` handling as delegated to hardware; RX/TX state is shared across hardirq/thread via flags and barriers, so ordering correctness matters.
