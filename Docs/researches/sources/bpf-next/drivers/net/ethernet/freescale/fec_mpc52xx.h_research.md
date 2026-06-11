# Research: sources/bpf-next/drivers/net/ethernet/freescale/fec_mpc52xx.h

Source group: `group-002454-c8582159cdf7`
Grouped report: `Docs/researches/groups/group-002454-c8582159cdf7_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_mpc52xx.h`
Purpose: register map, bit definitions, and constants for the MPC52xx FEC/BestComm driver pair.

Important symbols/configuration:
- `struct mpc52xx_fec` maps the entire MMIO register block with explicit offsets.
- Tunables are simple and fixed: `FEC_RX_BUFFER_SIZE`, `FEC_RX_NUM_BD`, `FEC_TX_NUM_BD`, `FEC_RESET_DELAY`, `FEC_WATCHDOG_TIMEOUT`.
- Defines interrupt/event masks (`FEC_IEVENT_*`, `FEC_IMASK_*`), MAC control bits (`FEC_RCNTRL_*`, `FEC_TCNTRL_*`, `FEC_ECNTRL_*`), MII frame fields, FIFO controls, reset controls, and xmit FSM flags.
- Exposes `extern struct platform_driver mpc52xx_fec_mdio_driver` for module-registration ordering.

Dependencies:
- Includes phylib types only; otherwise this is a self-contained hardware definition header for the MPC52xx branch.

Integration role:
- Shared by both `fec_mpc52xx.c` and `fec_mpc52xx_phy.c`.
- Serves as the local ABI between driver code and the MPC52xx FEC register block.

Risks:
- This register struct must match hardware exactly; padding or offset mistakes would corrupt IO.
- Endianness assumptions are implicit in users calling `in_be32/out_be32`.

Study notes:
- Read this alongside uses in `mpc52xx_fec_hw_init`, interrupt handlers, and MDIO transfer code.
- It is unrelated to the `fec.h` descriptor layout used by the generic FEC driver.
