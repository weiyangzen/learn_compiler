# Research: sources/bpf-next/drivers/input/mouse/elan_i2c_i2c.c

Source group: `group-002026-5fbfe763299f`
Grouped report: `Docs/researches/groups/group-002026-5fbfe763299f_research.md`

## `sources/bpf-next/drivers/input/mouse/elan_i2c_i2c.c`
Purpose: Raw-I2C transport backend for Elan touchpads, implementing command/read/write primitives, device discovery, information queries, IAP firmware-update operations, and report retrieval.

- Important symbols/config:
  `ETP_I2C_*` constants define the raw 16-bit command/register map.
  `elan_i2c_read_block()` and `elan_i2c_write_cmd()` are the core low-level helpers around `i2c_transfer`.
  Firmware update support includes flash key setup, IAP mode switching, IAP page-size negotiation, page writes with per-page checksum trailers, and explicit reset completion handling.
- Dependencies:
  Implements the `elan_transport_ops` contract from `elan_i2c.h`.
  Uses completion signaling from the core during firmware-reset handling.
- Integration role:
  Supplies `elan_i2c_ops`, the richer backend used when full I2C functionality is available.
  Supports baseline reads, report descriptors, high-precision report lengths, and complete firmware flashing lifecycle.
- Behavior highlights:
  Initialization resets the device, reads a reset ACK, then fetches device and report descriptors.
  Version/product/checksum/max/resolution/trace queries map directly onto 16-bit command reads.
  `elan_i2c_prepare_fw_update()` verifies/enters IAP mode, optionally configures IAP type for larger pages, and confirms the flash password.
  `elan_i2c_finish_fw_update()` re-enables IRQs, triggers reset, waits for completion, then re-disables IRQs after the reset ACK path.
- Risks:
  Firmware update path is timing-sensitive and assumes specific reset/ACK behavior.
  Some command parsing varies by `pattern`; older pattern-0 devices follow different version/IC-type semantics.
  `elan_i2c_get_pattern()` treats `0xFFFF` as “old pattern 0”, which is a protocol-specific fallback that may mask other failures.
- Study notes:
  Compared with SMBus, this backend has fuller protocol coverage and supports larger, direct report reads.
  The firmware writer embeds checksum bytes after each page payload rather than using a separate command.
