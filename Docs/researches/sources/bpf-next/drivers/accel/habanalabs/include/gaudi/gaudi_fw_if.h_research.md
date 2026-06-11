# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_fw_if.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_fw_if.h`
- Purpose: firmware-interface constants and small structs shared between Gaudi driver and firmware.
- Important symbols/config: MSI indices for event queue and selected NIC ports; firmware image offsets (`UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`); `HBM_TEMP_ADJUST_COEFF`; `enum gaudi_nic_axi_error`; `struct eq_nic_sei_event` packing AXI error cause and sub-ID into 64 bits; `struct gaudi_cold_rst_data` union exposing `spsram_init_done` plus raw little-endian word; `GAUDI_PLL_FREQ_LOW`.
- Dependencies: requires Linux integer types like `__u8`, `__le32`; no local includes shown, so includers must already provide those definitions.
- Integration role: shared ABI surface for event queue payloads, cold-reset scratch state, firmware placement, and selected interrupt semantics.
- Risks: layout-sensitive structs must remain firmware-compatible; endian-qualified members imply explicit wire/storage format; comments say `id` can be 0 or 1 for some causes, so generic consumers should not overgeneralize.
- Study notes: this file is small but ABI-relevant; any change would require coordinated firmware and host updates.
