# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/i2c.c

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/i2c.c`
- Purpose: implements the mlxsw bus backend over Mellanox’s I2C mailbox interface, including command transport, mailbox discovery, and optional IRQ-driven event delivery.
- Important symbols: `struct mlxsw_i2c` stores mailbox geometry, core pointer, bus info, block size, and IRQ state; `mlxsw_i2c_cmd()` is the central command path; `mlxsw_i2c_write_cmd()` / `mlxsw_i2c_write_init_cmd()` manipulate command interface registers; `mlxsw_i2c_get_mbox()` discovers local mailbox offsets after an immediate `QUERY_FW`.
- Configuration/protocol: many constants define ASIC I2C register layout and mailbox transfer constraints (`MLXSW_I2C_CIR2_BASE`, `MLXSW_I2C_MBOX_*`, `MLXSW_I2C_BLK_*`, timeout/retry values). Fast-path IRQ defaulting only applies to slave address `0x37`.
- Dependencies: Linux I2C core, IRQ/workqueue APIs, mlxsw command/core/resources layers, and optional `mlxreg` hotplug platform data.
- Integration role: registers a `struct mlxsw_bus` named `"i2c"` whose `cmd_exec` uses chunked mailbox reads/writes and whose event path schedules `mlxsw_core_irq_event_handlers_call()` from an IRQ work item.
- Risks: command serialization is coarse-grained with one mutex around the whole mailbox; transient I2C short transfers are retried in ad hoc loops. The code treats “write transaction” and “initialization query with immediate output” as two different wire paths, so mailbox assumptions must stay aligned with firmware behavior.
- Study notes: there is no data packet TX/RX implementation on I2C (`skb_transmit_busy()` always false, `skb_transmit()` returns 0), so this backend is control-plane only. Probe bootstraps the device by issuing `QUERY_FW` before the core exists, specifically to obtain mailbox offsets.
