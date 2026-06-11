# Research: sources/bpf-next/drivers/input/serio/arc_ps2.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/arc_ps2.c`
- Purpose: serio driver for Synopsys ARC PS/2 controller blocks with two ports.
- Important symbols: `struct arc_ps2_data` / `struct arc_ps2_port`, shared IRQ handler `arc_ps2_interrupt()`, RX drain helper `arc_ps2_check_rx()`, address calculator `arc_ps2_calc_addr()`.
- Dependencies: platform resources, OF compatible `snps,arc_ps2`, serio core, MMIO accessors.
- Integration role: dual-port serio host that registers two child `serio` ports and multiplexes their interrupts.
- Risks: RX drain has a hard timeout and logs “hardware stuck” if status never clears; parity and overflow are mapped, but both ports share one IRQ and one device-level state block.
- Study notes: the split between controller-level state and per-port `serio` objects is the main architectural detail.
