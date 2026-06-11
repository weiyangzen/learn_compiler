# Research: sources/bpf-next/drivers/net/can/cc770/cc770_isa.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/cc770/cc770_isa.c`
ISA/PC-104 wrapper for the CC770 core supporting MMIO, direct I/O-port, and indirect address/data-port access, with up to `MAXDEV` instances configured entirely through module parameters. Important configuration is the parameter arrays (`port`, `mem`, `irq`, `clk`, `cir`, `cor`, `bcr`, `indirect`), the three read/write accessor families, and `cc770_isa_probe()` which derives clock/interface defaults before calling `register_cc770dev()`. It depends on the shared `cc770` core plus ISA resource management (`request_region`, `request_mem_region`, `ioremap`) and serializes indirect port access with `cc770_isa_port_lock`. Risks/study notes: parameter inheritance from index `0` is deliberate but easy to misread, indirect mode changes claimed I/O size to 2 bytes, and cleanup paths differ between port and memory modes.
