# Research: sources/bpf-next/drivers/i2c/busses/i2c-cros-ec-tunnel.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-cros-ec-tunnel.c`
- Purpose: exposes a Linux I2C adapter that tunnels transfers through the ChromeOS Embedded Controller’s `EC_CMD_I2C_PASSTHRU` command.
- Important symbols/configuration: `ec_i2c_construct_message()` serializes `struct i2c_msg[]` into EC passthrough wire format; `ec_i2c_parse_response()` maps EC status bits to `-ETIMEDOUT`, `-ENXIO`, or `-EIO`; DT/firmware property `google,remote-bus` selects the remote EC bus; adapter retries are fixed to `I2C_MAX_RETRIES`.
- Dependencies: depends on ChromeOS EC protocol headers and `cros_ec_cmd_xfer_status()`, plus standard platform-device/ACPI/OF registration.
- Integration role: this is a translation shim only; it does not touch hardware directly and registers a normal `i2c_adapter` backed by EC RPC.
- Risks: 10-bit addressing is rejected; the EC may report fewer messages than requested, so callers must accept partial transaction completion semantics; the `request_buf`/`response_buf` members in `struct ec_i2c_device` are not used by the actual transfer path, suggesting stale structure fields or an incomplete small-buffer optimization.
