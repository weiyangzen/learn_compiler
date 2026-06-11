# Research: sources/bpf-next/drivers/tty/serial/pmac_zilog.h

Source group: `group-003385-7634b4d635dd`
Grouped report: `Docs/researches/groups/group-003385-7634b4d635dd_research.md`

## `sources/bpf-next/drivers/tty/serial/pmac_zilog.h`
- Purpose: shared header for the PowerMac Zilog driver, defining per-port state, ESCC register numbers/bitfields, helper macros, and inline accessors.
- Important types: `struct uart_pmac_port` extends `uart_port` with mate-channel linkage, platform-specific backing object (`macio_dev` or `platform_device`), cached Zilog registers `curregs[17]`, flags, parity mask, previous modem status, MMIO control/data pointers, and a short IRQ name.
- Key flags/macros: `PMACZILOG_FLAG_*` encode console/open/IRDA/internal-modem/extclk/TX-active/register-held state; `ZS_IS_*`, `ZS_TX_ACTIVE`, `ZS_WANTS_MODEM_STATUS`, etc. are the driver’s primary state predicates.
- Register interface: `read_zsreg()`, `write_zsreg()`, `read_zsdata()`, `write_zsdata()`, and `zssync()` abstract the split control/data register access pattern; the header also defines baud conversion helpers `BRG_TO_BPS` / `BPS_TO_BRG`.
- Hardware constants: exhaustive Z8530 read/write register bit definitions live here, including interrupt control, RX/TX character size, parity/stop configuration, modem/status bits, and special ESCC-enhanced register controls.
- Integration role: the `.c` file depends on this header for nearly all hardware semantics; understanding the driver requires reading `curregs[]` mutations alongside these constants rather than looking for higher-level abstractions.
- Risks/study notes: many behaviors in `pmac_zilog.c` are only understandable by tracking the shadow-register protocol defined here; mistakes around channel A/B semantics, `R7P` prime register handling, or `R0/R1/R3` interrupt meanings would be easy when modifying the driver.
