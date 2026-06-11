# Research: sources/bpf-next/drivers/tty/serial/sh-sci-common.h

Source group: `group-003388-0c8666129489`
Grouped report: `Docs/researches/groups/group-003388-0c8666129489_research.md`

## `sources/bpf-next/drivers/tty/serial/sh-sci-common.h`
Purpose: shared type/configuration header for Renesas/SuperH SCI-family serial drivers. It defines the per-IP register description model, clock identifiers, IRQ slot conventions, and the `struct sci_port` extension around `struct uart_port`.

Important symbols/configuration:
- Private port IDs `RSCI_PORT_SCIF16`, `RSCI_PORT_SCIF32`, `RSCI_PORT_SCIF32_SINGLE_TCLK` distinguish newer RSCI variants without consuming public `PORT_*` values.
- `enum SCI_CLKS` names all potential clock inputs the implementation may consult: functional clock, optional external clock, BRG sources, and divided clocks.
- IRQ indices are standardized as `SCIx_ERI_IRQ` .. `SCIx_TEI_IRQ`, with `SCIx_MUX_IRQ` as a synthetic muxed case.
- `SCI_SR(x)` / `SCI_SR_RANGE(x, y)` encode supported sampling rates as bitmasks.

Integration role:
- `struct sci_port_params` describes a register layout, FIFO size, overrun/error semantics, and supported sample-rate mask for one hardware register type.
- `struct sci_port_ops` is the internal indirection layer for register access, TX/RX routines, console preparation, FIFO trigger control, and suspend-register sizing.
- `struct sci_of_data` bundles `params`, `uart_ops`, `ops`, `regtype`, and `type` for OF matching.

Risks/quirks:
- `SCI_NR_REGS` is fixed at 20 and comments say the count is “used by sci only”; array users must stay aligned with the implementation enum in `sh-sci.c`.
- `struct sci_port` includes many optional DMA, timer, GPIO, and reset-control fields behind config guards, so lifetime/ownership is nontrivial in the C file.
- The header declares interfaces like `sci_startup()`, `sci_shutdown()`, `sci_pm()`, `sci_scbrr_calc()` that the implementation exports; ABI inside the driver family depends on these exact signatures.

Study notes:
- This header is the schema for the driver’s “register-map-as-data” design.
- Understanding `struct sci_port_params`, `struct sci_port_ops`, and `struct sci_port` is prerequisite for reading `sh-sci.c`.
