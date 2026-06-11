# Research: sources/bpf-next/include/linux/mfd/intel-m10-bmc.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/intel-m10-bmc.h`
Purpose: main shared interface for Intel MAX 10 BMC devices, including CSR address maps for N3000/N6000 generations, RSU doorbell/authentication protocol fields, flash access abstraction, and parent device state. Important symbols: platform-specific register constants, RSU progress/status encodings, flash mux/control bits, `struct m10bmc_csr_map`, `struct intel_m10bmc_platform_info`, `struct intel_m10bmc_flash_bulk_ops`, `enum m10bmc_fw_state`, `struct intel_m10bmc`, and helpers like `m10bmc_raw_read()`, `m10bmc_sys_read()`, and `m10bmc_fw_state_set()`. Dependencies/integration: depends on regmap, bitfield helpers, rwsems, MFD cells, and sysfs attribute groups; child drivers and secure-update logic share this parent object. Risks/study notes: the header encodes multiple hardware generations with different system/flash maps, so correct `csr_map` selection is critical. Flash write operations are explicitly serialized via lock/unlock callbacks, and the firmware-state tracking exists because register handshakes may be unavailable during secure update.
