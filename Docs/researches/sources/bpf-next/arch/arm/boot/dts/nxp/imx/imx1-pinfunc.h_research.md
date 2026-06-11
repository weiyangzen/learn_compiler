# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx1-pinfunc.h

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx1-pinfunc.h`
- Purpose: i.MX1 pinmux binding header for DTS pinctrl nodes.
- Important symbols: comments define the binary layout of the mux ID tuple; each macro is emitted as two cells, `<pin mux_id>`, e.g. `MX1_PAD_A24__A24 0x00 0x004`.
- Dependencies: consumed by DTS files and by the i.MX1 pinctrl binding semantics described in the file comments.
- Integration role: provides symbolic encodings for primary, alternate, and GPIO modes across ports 1-4, covering address/data bus, CSI, SIM, SSI, UART, SPI, LCD, USB, and timer-related pins.
- Risks: this older format is compact but opaque; the second cell encodes direction and GPIO input/output policy, not just mux mode. Using a visually similar macro with the wrong trailing value can misconfigure pad direction or interrupt behavior.
- Study notes: unlike newer `PINMUX_PIN()` tables, these macros are already expanded tuples. The header comments are essential because the numeric literals are not self-describing.
