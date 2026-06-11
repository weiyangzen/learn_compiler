## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_defines.h`
- Purpose: central register/bitfield constant header for the Intel `igc` driver. It encodes MMIO register semantics, descriptor layouts, PHY/NVM values, WoL flags, interrupt bits, TSN/PTP/PTM controls, and speed/duplex advertisement values.
- Important symbols/configuration: descriptor alignment requirements (`REQ_{TX,RX}_DESCRIPTOR_MULTIPLE`), error codes (`IGC_ERR_*`), link/speed constants (`IGC_STATUS_SPEED_*`, `ADVERTISE_*`), interrupt masks (`IGC_ICR_*`, `IGC_IMS_*`), NVM/flash control (`IGC_EECD_*`, `IGC_NVM_*`), RX/TX buffer sizing via `FIELD_PREP`, TSN queueing controls (`IGC_TQAV*`, `IGC_TXQCTL_*`), EEE/LTR/PTM controls.
- Dependencies: relies on `<linux/bitfield.h>` for `BIT`, `GENMASK`, `FIELD_PREP`; consumed broadly by MAC/PHY/NVM/ethtool/diagnostic code.
- Integration role: this file is the hardware ABI vocabulary for the rest of the driver. Higher-level code manipulates registers almost entirely through these symbolic masks/shifts.
- Risks/study notes: mixed legacy hex literals and newer `BIT/GENMASK/FIELD_PREP` helpers make review harder; several groups are highly hardware-specific and easy to misuse if masks/shifts are combined incorrectly. This header is also where queue-count assumptions appear implicitly (`4` queues, `MAX_MTA_REG`, TSN queue limits).

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_diag.c`
- Purpose: implements ethtool self-test helpers for register, EEPROM, and link diagnostics.
- Important symbols/configuration: `reg_test[]` drives the register test plan; `reg_pattern_test()` writes fixed patterns and checks masked readback; `reg_set_and_check()` does direct set/read validation; `igc_reg_test()`, `igc_eeprom_test()`, `igc_link_test()` are exported entry points.
- Dependencies: uses `rd32/wr32`, `IGC_*` register macros, `hw->nvm.ops.validate`, `igc_has_link()`, `ssleep()`, and netdev logging. Data layout for tests comes from `struct igc_reg_test` in `igc_diag.h`.
- Integration role: called by ethtool offline/online self-tests in `igc_ethtool.c`; touches live hardware state and restores prior register values after each probe.
- Risks/study notes: this is destructive test code for some registers and assumes writes are safe in the current device state. `igc_link_test()` hardcodes a 5-second sleep and only checks carrier presence, so it is more smoke test than deep validation. Interrupt/loopback slots are not implemented here.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_diag.h`
- Purpose: public interface and small data model for driver diagnostics.
- Important symbols/configuration: prototypes for `igc_reg_test`, `igc_eeprom_test`, `igc_link_test`; `struct igc_reg_test` describes a register block, iteration length, test type, mask, and write value; test type enums are `PATTERN_TEST`, `SET_READ_TEST`, `TABLE32_TEST`, `TABLE64_TEST_LO`, `TABLE64_TEST_HI`.
- Dependencies: depends on `struct igc_adapter` being visible from the including translation unit; intended for `igc_diag.c` and `igc_ethtool.c`.
- Integration role: defines the table-driven contract that lets ethtool self-test code stay generic while the actual register list lives in `igc_diag.c`.
- Risks/study notes: comments describe possible “setup-only” writes, but no dedicated test type exists for that in this header. The API surface is intentionally small.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_dump.c`
- Purpose: debug-only dump utilities for registers and TX/RX ring contents.
- Important symbols/configuration: `igc_reg_info_tbl[]` lists a small curated register set; `igc_regdump()` special-cases per-queue register arrays; `igc_rings_dump()` prints queue summaries, descriptor contents, DMA addresses, timestamps, and optionally packet data; `igc_regs_dump()` iterates the table.
- Dependencies: uses `netif_msg_*` runtime debug gating, `IGC_{TX,RX}_DESC` accessors, descriptor unions, DMA helper macros, `print_hex_dump()`, and various ring fields from `struct igc_ring`.
- Integration role: operational debugging aid for developers/support when message level enables hardware / TX done / RX status / packet data traces.
- Risks/study notes: heavy logging and full packet hex dumps can leak traffic contents and be expensive. The code assumes descriptor/ring memory remains coherent while dumping; output is best-effort diagnostics, not a synchronized snapshot.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_ethtool.c`
- Purpose: main ethtool control plane for the driver: stats, self-tests, EEPROM access, ring sizing, coalescing, RSS, ntuple filters, channels, EEE, MAC Merge/MM, timestamping, link settings, WoL, and private flags.
- Important symbols/configuration: `igc_gstrings_stats[]` and `igc_gstrings_net_stats[]` define exported stat names/offsets; `igc_ethtool_ops` registers the full ethtool callback table; `IGC_PRIV_FLAGS_*` expose `legacy-rx` and `reverse-tsn-txq-prio`; RSS and ntuple paths manipulate `IGC_MRQC`, `adapter->rss_indir_tbl`, and `adapter->nfc_rule_list`.
- Dependencies: broad dependency hub over core driver state (`struct igc_adapter`, `struct igc_hw`, ring resources, stats locks), Linux ethtool APIs, PM, MDIO, TSN/MM helpers, NVM ops, PHY ops, PTP clock support, and diagnostic helpers from `igc_diag.c`.
- Integration role: this is the user-kernel management surface for the NIC. Most externally visible runtime reconfiguration flows enter here and fan out into reset/reinit, MMIO writes, queue resource rebuilds, or rule programming.
- Risks/study notes: `igc_ethtool_get_regs()` contains a known ABI-preserving indexing bug where `RAL/RAH` entries are overwritten by later register blocks and then duplicated later; consumers must use the preserved duplicate slots if they care. Ring resizing carefully avoids changing ring object addresses because MSI-X handlers hold pointers. NFC rule logic supports only a constrained subset of Ethernet-flow matching; validation is split between ethtool parsing and lower-level add/del helpers. Many setters perform live resets/reinits and depend on `__IGC_RESETTING` serialization.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_hw.h`
- Purpose: core hardware model header defining device IDs, operation tables, hardware sub-structures, and stats layout.
- Important symbols/configuration: PCI device IDs for i225/i226 variants; operation vtables `igc_mac_operations`, `igc_nvm_operations`, `igc_phy_operations`; central `struct igc_hw` aggregating MAC/FC/NVM/PHY/bus/dev-spec state; `struct igc_hw_stats` enumerates MAC counters collected by the driver.
- Dependencies: includes the lower-level register/define/MAC/PHY/NVM headers plus kernel net/types headers. `extern const struct igc_info igc_base_info` indicates per-device initialization elsewhere.
- Integration role: this is the shared internal ABI across the driver’s MAC/PHY/NVM layers. Most C files dereference `hw->...ops` and fields from here.
- Risks/study notes: function-pointer-heavy design means behavior is device-family dependent and not obvious from call sites alone. `dev_spec` is a union with only `_base` visible here, suggesting family-specific extensions live elsewhere. Stats layout is part of the ethtool export contract via offset-based reads.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_i225.c`
- Purpose: i225/i226-family specific NVM, semaphore, EEE, flash, and LTR handling.
- Important symbols/configuration: semaphore paths (`igc_get_hw_semaphore_i225`, `igc_acquire_swfw_sync_i225`, `igc_release_swfw_sync_i225`), NVM read/write/update/validate implementations, flash presence detection, `igc_set_eee_i225()`, and `igc_set_ltr_i225()`.
- Dependencies: uses `igc_hw` op tables, generic helpers such as `igc_read_nvm_eerd`, `igc_validate_nvm_checksum`, `igc_put_hw_semaphore`, speed/duplex MAC ops, and many `IGC_*` register constants from `igc_defines.h`.
- Integration role: this file plugs family-specific methods into `hw->nvm.ops` and provides power/performance policy hooks used after link changes and EEE configuration.
- Risks/study notes: both `igc_read_nvm_srrd_i225()` and `igc_write_nvm_srwr_i225()` loop in chunks but pass `offset` instead of `offset + i` to the underlying read/write helper, which would duplicate/overwrite the first chunk for multi-chunk operations. Flash update and checksum paths are sensitive to sequencing and semaphore ownership. `igc_set_ltr_i225()` derives latency thresholds from buffer size and speed; its `size < 0` guard is effectively dead with the visible masking logic.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_i225.h`
- Purpose: small public header for i225-specific helpers.
- Important symbols/configuration: exports SW/FW semaphore APIs, NVM init/flash detection, EEE configuration, and LTR setup.
- Dependencies: expects `struct igc_hw` and integer typedefs from the surrounding driver headers.
- Integration role: lets generic MAC/base code call into i225-specific implementations without exposing the entire implementation file.
- Risks/study notes: narrow surface, but these functions are central to safe NVM/PHY arbitration and power-management behavior.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_leds.c`
- Purpose: integrates the NIC’s LED control register with the Linux LED subsystem and netdev trigger model.
- Important symbols/configuration: three LEDs are exposed (`IGC_NUM_LEDS`); `igc_led_select()` maps logical LED index to `IGC_LEDCTL` mask/shift/blink bits; `igc_led_set/get()` wrap PM + mutex-protected MMIO; `igc_led_hw_control_*` translates netdev trigger flags to hardware link/activity modes.
- Dependencies: Linux LED core (`struct led_classdev`), PM runtime, netdev trigger UAPI bits, PCI helpers, and driver MMIO access through `rd32/wr32`.
- Integration role: optional user-visible LED management layer for link/activity indication, registered per-netdevice by `igc_led_setup()` and cleaned up by `igc_led_free()`.
- Risks/study notes: `igc_setup_ldev()` assigns `led_cdev->name` to a stack buffer (`led_name`), leaving a dangling pointer after return; that is a serious lifetime bug. `igc_led_hw_control_get()` does not initialize `*flags` for ON/OFF or unknown modes. PM calls ignore `pm_runtime_get_sync()` error handling.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_mac.c`
- Purpose: generic MAC-side hardware control: PCIe master disable, RX address programming, flow control setup, counter clearing, link-up handling, speed/duplex readout, management pass-through checks, and multicast filter programming.
- Important symbols/configuration: `igc_setup_link()` and `igc_config_fc_after_link_up()` implement flow-control negotiation policy; `igc_rar_set()` programs MAC addresses; `igc_check_for_copper_link()` reacts to PHY link changes and ends by calling `igc_set_ltr_i225()`; `igc_update_mc_addr_list()` hashes multicast addresses into `MTA`.
- Dependencies: relies on `hw->mac.ops` and `hw->phy.ops`, MMIO register helpers, N-way pause capability bits, i225 LTR helper, and management-related status registers.
- Integration role: this is the generic MAC behavior layer beneath netdev operations and above device-family-specific PHY/NVM pieces. It ties link state to flow control, multicast filtering, and power/latency configuration.
- Risks/study notes: flow-control resolution is spec-driven but complicated; behavior depends on autoneg outcome, user-requested mode, and `strict_ieee`. `igc_update_mc_addr_list()` rewrites the entire multicast table from the computed shadow state, so callers must provide the full packed list. `igc_check_for_copper_link()` always calls `igc_set_ltr_i225()` on exit, even on error paths, which couples link detection with latency policy.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_mac.h`
- Purpose: public declarations for generic MAC helper routines and management-mode enum.
- Important symbols/configuration: exports link/flow-control helpers, semaphore release, RX address setup, multicast programming, and speed/duplex accessors; defines `enum igc_mng_mode`.
- Dependencies: includes `igc_hw.h`, `igc_phy.h`, and `igc_defines.h`, so it sits at the interface between generic MAC logic and the rest of the driver.
- Integration role: header consumed by implementation and by other driver layers that need generic MAC services via direct calls rather than function pointers.
- Risks/study notes: the declared helpers are stateful and hardware-facing; callers must generally ensure the device is powered, reset-safe, and serialized appropriately.
