# Research: sources/bpf-next/drivers/fpga/intel-m10-bmc-sec-update.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/intel-m10-bmc-sec-update.c`
- Purpose: Secure firmware update driver for Intel MAX10 BMC devices, built on the firmware-upload subsystem and M10 BMC regmap access.
- Important symbols: `struct m10bmc_sec`, `m10bmc_sec_prepare()`, `m10bmc_sec_fw_write()`, `m10bmc_sec_poll_complete()`, cancel/cleanup hooks, sysfs security attributes for root-entry hashes, canceled CSKs, and flash count.
- Dependencies: `intel-m10-bmc` core interfaces, `regmap`, firmware upload framework, xarray for unique firmware-upload names, and CSR map data supplied by the parent MFD.
- Integration role: Provides secure remote-system-update flow and security introspection for Intel accelerator boards; uses device-specific RSU status decoding through `m10sec_n3000_ops` / `m10sec_n6000_ops`.
- Risks: Update sequencing is state-machine heavy and hardware-specific. Asynchronous cancel only sets a flag; actual register writes happen synchronously later. Flash write locking is optional and depends on `flash_bulk_ops`.
- Study notes: The code separates transport (`m10bmc_sec_read/write`) from RSU protocol. The sysfs “security” group is evidence/debug focused; the firmware-upload path is the active update mechanism.
