# Research: sources/bpf-next/drivers/input/serio/altera_ps2.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/altera_ps2.c`
- Purpose: host driver for the Altera University Program PS/2 controller, exposing one `serio` port.
- Important symbols: `struct ps2if`, IRQ handler `altera_ps2_rxint()`, simple MMIO write path `altera_ps2_write()`, and open/close functions that toggle RX IRQs.
- Dependencies: platform resources, IRQs, MMIO helpers, serio core, OF compatibles `ALTR,ps2-1.0` / `altr,ps2-1.0`.
- Integration role: classic serio host adapter for Altera FPGA-based PS/2 hardware.
- Risks: RX loop trusts status word layout and reports no parity/frame flags; transmit path is fire-and-forget with no timeout/ready check.
- Study notes: straightforward minimal serio host; good reference for the basic serio registration pattern.
