# Research: sources/bpf-next/drivers/input/mouse/elan_i2c_smbus.c

Source group: `group-002026-5fbfe763299f`
Grouped report: `Docs/researches/groups/group-002026-5fbfe763299f_research.md`

## `sources/bpf-next/drivers/input/mouse/elan_i2c_smbus.c`
Purpose: SMBus transport backend for Elan touchpads, implementing a reduced command set, block-based report retrieval, and SMBus-compatible firmware update primitives.

- Important symbols/config:
  `ETP_SMBUS_*` constants define the SMBus command map.
  Initialization expects a fixed 5-byte hello packet of `0x55` bytes before enabling the touchpad.
  Firmware update uses block writes split into two half-page transfers due to SMBus transfer-size limits.
- Dependencies:
  Implements the same `elan_transport_ops` interface as the I2C backend.
  Uses only SMBus byte/block helpers, not raw `i2c_transfer`.
- Integration role:
  Supplies `elan_smbus_ops` for adapters without full I2C support but with the necessary SMBus capabilities.
  Core logic remains unchanged because this file matches the same ops surface.
- Behavior highlights:
  Several operations are simplified relative to raw I2C: `power_control()` is a no-op, `get_pattern()` always returns 0, and firmware-finish handling has no special reset-completion logic.
  Report retrieval reads from `ETP_SMBUS_PACKET_QUERY`, with a special short length for `ETP_TP_REPORT_ID2`.
  SMBus firmware flashing requires explicit flash-key setup, password write/readback, reset, and two-step half-page programming.
- Risks:
  Capability is visibly narrower than the I2C backend; some semantics are approximated rather than queried (`power_control`, `pattern`, pressure adjustment).
  Endianness differs from the I2C backend for several reads (`be16_to_cpup` vs `le16_to_cpup`), so mixing assumptions across transports would be dangerous.
  Fixed pattern 0 and limited packet space mean newer high-precision/report-feature combinations may not map cleanly.
- Study notes:
  This backend is intentionally conservative and shaped by SMBus protocol limits.
  The core’s transport abstraction is validated here: the same higher-level driver can tolerate major differences in capability and implementation detail.
