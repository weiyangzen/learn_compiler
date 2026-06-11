# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp_reg.h

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp_reg.h`
Register and bitfield definitions for the KSZ PTP/trigger block and per-port PTP timestamp interrupt registers.

Important symbols/configuration:
- Global PTP clock control/status registers: `REG_PTP_CLK_CTRL`, `REG_PTP_CTRL_STAT__4`, `REG_PTP_MSG_CONF1`, `REG_PTP_SUBNANOSEC_RATE`.
- Trigger-unit programming registers: `REG_TRIG_TARGET_*`, `REG_TRIG_CTRL__4`, `REG_TRIG_CYCLE_WIDTH`, `REG_TRIG_PULSE_WIDTH__4`.
- Pin/LED routing definitions for LAN937x GPIO-perout use.
- Per-port timestamp registers and interrupt bits: `REG_PTP_PORT_SYNC_TS`, `REG_PTP_PORT_XDELAY_TS`, `REG_PTP_PORT_PDRESP_TS`, `REG_PTP_PORT_TX_INT_STATUS__2`, message index constants.

Dependencies/integration:
- Consumed directly by `ksz_ptp.c`.
- Represents ABI-relevant hardware programming constants; wrong values would corrupt PHC/timestamp/perout behavior.

Risks:
- This header encodes hardware contract directly; any typo changes device programming semantics.
- Mixed register widths and suffix conventions (`__2`, `__4`) matter for correct accessor choice.

Study notes:
- Best read alongside `ksz_ptp.c`; this file provides the numeric map, while `ksz_ptp.c` provides sequencing and policy.
