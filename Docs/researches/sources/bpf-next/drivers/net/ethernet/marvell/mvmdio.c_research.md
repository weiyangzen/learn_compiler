# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvmdio.c

Source group: `group-002527-638193782c3b`
Grouped report: `Docs/researches/groups/group-002527-638193782c3b_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvmdio.c`
- Purpose: shared Marvell MDIO/XSMI bus driver. It centralizes serialized access to the SMI hardware block that multiple Ethernet MACs share, exposing a Linux `mii_bus` for Clause 22 (`SMI`) and Clause 45 (`XSMI`) PHY transactions.
- Important symbols/configuration: `struct orion_mdio_dev` stores register base, up to four clocks, optional completion IRQ, and waitqueue; `enum orion_mdio_bus_type` selects classic SMI vs XSMI; `orion_mdio_wait_ready()` abstracts completion by polling or interrupt; register definitions cover busy/read-valid bits, XSMI address/management/config registers, and optional MDC clock divisor programming.
- Dependencies: mdiobus core, OF/ACPI MDIO registration helpers, clock framework, IRQ/waitqueue primitives, `read_poll_timeout_atomic()`, and platform resources. Consumers are not in this file, but comments explicitly say `mvneta` and `mv643xx_eth` use it.
- Integration role: probe allocates `mii_bus` plus private state, maps registers, enables clocks, optionally configures XSMI MDC frequency from `clock-frequency`, optionally enables “SMI done” interrupt if the register window is large enough, then registers the bus with OF or ACPI discovery. Remove disables interrupt masking, unregisters the bus, and unwinds clocks.
- Risks: writes do not wait for post-write completion, so callers depend on a later wait before reusing the bus; timeout/error handling is coarse and logs only generic “busy too long” / invalid-read messages; clock handling mixes `of_clk_get()` and `clk_get_optional()` plus manual `clk_put()`, so lifetime assumptions matter; interrupt mode is only used when the MMIO resource includes the error interrupt registers.
- Study notes: SMI and XSMI share the same wait abstraction but have different busy/valid bits and register layouts; XSMI Clause 45 accesses are two-step (write address register, then issue mgmt op); the driver intentionally exists as a shared serialization point rather than per-MAC logic, which explains why MAC drivers refer to PHYs by MDIO bus ID instead of talking to hardware directly.
