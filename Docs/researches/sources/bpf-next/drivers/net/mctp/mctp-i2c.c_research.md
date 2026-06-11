# Research: sources/bpf-next/drivers/net/mctp/mctp-i2c.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mctp/mctp-i2c.c`
Purpose: MCTP-over-SMBus/I2C transport driver that creates one MCTP `net_device` per eligible I2C adapter, while sharing a single slave `i2c_client` per root adapter/mux tree. It bridges I2C slave events into RX skbs and serializes TX through a per-netdev kernel thread.

Important symbols/config: `MCTP_I2C_MAXBLOCK/MAXMTU/MINMTU/BUFSZ`, `MCTP_I2C_COMMANDCODE`, `MCTP_I2C_TX_WORK_LEN/TX_QUEUE_LEN`, DT property `mctp-controller`; core structs are `mctp_i2c_dev`, `mctp_i2c_client`, and wire header `mctp_i2c_hdr`. Flow state is tracked via `key->dev_flow_state` with `NEW/ACTIVE/INVALID` values to keep I2C bus locks across request/response flows.

Dependencies/integration: Uses Linux I2C slave APIs (`i2c_slave_register`, `__i2c_transfer`, mux-root lookup), MCTP core (`mctp_register_netdev`, `mctp_sk_key`, `SKB_EXT_MCTP`), and netdev ops/header ops. Bus notifiers dynamically add/remove netdevs when adapters with `mctp-controller` appear or disappear.

Risks: Locking is subtle: `driver_clients_lock`, `sel_lock`, per-device `lock`, nested I2C bus locking, and async TX thread/flow release coordination. RX acceptance depends on `allow_rx` plus `rx_done` completion during unregister, so teardown races are carefully managed. Error handling intentionally leaks client state if `i2c_slave_unregister()` fails. Study notes: follow lifecycle through `probe -> new_client -> add_netdev`, and flow ownership through `mctp_i2c_get_tx_flow_state`, `mctp_i2c_xmit`, `mctp_i2c_release_flow`.
