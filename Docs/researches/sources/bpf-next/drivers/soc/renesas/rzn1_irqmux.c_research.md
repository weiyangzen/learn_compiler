# Research: sources/bpf-next/drivers/soc/renesas/rzn1_irqmux.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/rzn1_irqmux.c`
Purpose: Programs the RZ/N1 GPIO interrupt multiplexer from DT `interrupt-map`.

Important symbols/configuration: Output lines are fixed to GIC SPI 103-110. `rzn1_irqmux_parent_args_to_line_index()` validates the parent interrupt specifier is `GIC_SPI` with three cells and maps SPI number to mux line index. `rzn1_irqmux_probe()` verifies child `#interrupt-cells = <1>` and `#address-cells = <0>`, iterates parsed `interrupt-map` entries, rejects duplicate output lines via bitmap, and writes each source hwirq to the corresponding register slot.

Dependencies/integration: DT interrupt-map parser, GIC binding constants, simple MMIO programming.

Risks/study notes: The driver trusts `child_imap[0]` as the source hwirq because address cells are zero. It performs one-shot setup only; no runtime reconfiguration or readback validation.
