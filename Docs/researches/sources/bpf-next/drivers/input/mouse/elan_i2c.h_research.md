# Research: sources/bpf-next/drivers/input/mouse/elan_i2c.h

Source group: `group-002026-5fbfe763299f`
Grouped report: `Docs/researches/groups/group-002026-5fbfe763299f_research.md`

## `sources/bpf-next/drivers/input/mouse/elan_i2c.h`
Purpose: Shared interface definition for the Elan I2C/SMBus touchpad driver family, including report constants, firmware-update constants, transport abstraction, and common mode enums.

- Important symbols/config:
  Report layout constants define offsets for report ID, touch info, finger data, hover info, and optional high-precision MK data.
  Firmware-update constants define page sizes, IAP start address, signature size, and firmware filename pattern `elan_i2c_%d.0.bin`.
  `struct elan_transport_ops` is the key abstraction: every transport must implement initialization, power/sleep, calibration, information queries, firmware update primitives, and report retrieval.
- Dependencies:
  Uses standard kernel types and forward declarations for `i2c_client` and `completion`.
  Implemented by `elan_i2c_i2c.c` and `elan_i2c_smbus.c`; consumed by `elan_i2c_core.c`.
- Integration role:
  This header is the contract that lets the core logic stay transport-agnostic while supporting both raw I2C and SMBus backends.
- Risks:
  Firmware filename/product-ID conventions and page size constants are ABI-like expectations for userspace firmware delivery.
  Report offsets are shared assumptions across transports and ISR parsing; any mismatch would corrupt event decoding.
- Study notes:
  The transport ops surface is broad because the core owns nearly all policy, including sysfs, PM, and ISR behavior.
  The distinction between `IAP_MODE` and `MAIN_MODE` is central to the firmware update path.
