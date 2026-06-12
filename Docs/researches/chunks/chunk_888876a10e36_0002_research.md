# Chunk Research: chunk_888876a10e36_0002

Source path: `sources/linux/drivers/net/ethernet/intel/igb/igb_main.c`
Line range: 9558-10314

## Scope

This chunk is the final section of `igb_main.c`. It starts inside `igb_deliver_wake_packet()` and then defines suspend/resume and shutdown callbacks, PCIe AER error-recovery callbacks, SR-IOV/VF administrative netdev operations, VMDq virtualization register setup, DMA coalescing setup, I2C byte access wrappers, queue reinitialization, NFC filter hardware restore/erase helpers, PM ops, and the final `pci_driver igb_driver` registration object.

The visible code is mostly callback glue between Linux subsystems and the igb adapter/hardware state. It does not define probe/remove/open/close/reset internals, but it wires this file's late callbacks into PCI, PM, netdev, I2C, and SR-IOV flows.

## APIs And Entry Points

- `igb_deliver_wake_packet(netdev)` tail: reads `E1000_WUPL`, validates wake-packet length against `E1000_WUPM_BYTES`, allocates an aligned skb, copies `E1000_WUPM` MMIO bytes, sets protocol with `eth_type_trans()`, and injects it via `netif_rx()`.
- `igb_suspend()`, `igb_resume()`, `igb_runtime_suspend()`, `igb_runtime_resume()`, `igb_runtime_idle()`: device PM callbacks. Runtime and system suspend share `__igb_shutdown()` from the previous chunk; runtime and system resume share `__igb_resume()`.
- `igb_shutdown(pdev)`: PCI shutdown callback that calls `__igb_shutdown()` and, during `SYSTEM_POWER_OFF`, programs wake-from-D3 and moves the device to `PCI_D3hot`.
- `igb_pci_sriov_configure(dev, num_vfs)`: PCI SR-IOV configure callback. Under `CONFIG_PCI_IOV`, zero disables VFs and nonzero enables VFs, returning either an error or the requested VF count. Without PCI IOV support it returns 0.
- `igb_io_error_detected()`, `igb_io_slot_reset()`, `igb_io_resume()`: PCI error recovery handlers referenced by `igb_err_handler`.
- `igb_ndo_set_vf_mac()`, `igb_ndo_set_vf_bw()`, `igb_ndo_set_vf_spoofchk()`, `igb_ndo_set_vf_trust()`, `igb_ndo_get_vf_config()`: netdev SR-IOV administrative callbacks registered earlier in `igb_netdev_ops`.
- `igb_read_i2c_byte()` and `igb_write_i2c_byte()`: exported hardware-layer I2C hooks declared in `e1000_82575.h` and installed in `e1000_82575.c` MAC/PHY ops.
- `igb_reinit_queues(adapter)`: exported helper declared in `igb.h`, used by ethtool channel changes to close, reset interrupt capability, rebuild the interrupt/queue scheme, and reopen if the netdev is running.
- `igb_nfc_filter_exit()` and `igb_nfc_filter_restore()`: internal helpers used by down/up configuration paths to erase or restore ntuple/classifier flower hardware filters.
- `igb_pm_ops` and `igb_driver`: final registration objects for PM and PCI driver integration.

## Control Flow

`__igb_resume(dev, rpm)` is the central resume path. It restores PCI power/state, verifies presence, enables MMIO access, sets bus mastering, disables D3 wake enables, allocates interrupt/queue resources via `igb_init_interrupt_scheme()`, resets hardware with `igb_reset()`, reacquires firmware/hardware ownership with `igb_get_hw_control()`, optionally delivers a wake packet if `E1000_WUS` contains `WAKE_PKT_WUS`, clears wake status, and if the interface is running calls `__igb_open(netdev, true)`. System resume wraps the open/attach path in `rtnl_lock()`, while runtime resume passes `rpm=true` and skips the RTNL lock in this function.

`igb_runtime_idle()` checks link state with `igb_has_link()`. If there is no link it schedules a runtime suspend in five seconds, but still returns `-EBUSY`, keeping the PM core from immediately autosuspending through the idle return path.

PCI error recovery splits into three callbacks. `igb_io_error_detected()` treats `pci_channel_io_normal` as recoverable without teardown, detaches the netdev for other states, disconnects permanently on `pci_channel_io_perm_failure`, otherwise takes RTNL, calls `igb_down()` for a running interface, disables the PCI device, and asks for a slot reset. `igb_io_slot_reset()` reenables memory BAR access, restores PCI state, disables D3 wake, restores `hw->hw_addr` from `adapter->io_addr`, resets hardware, clears wake status, and reports recovered or disconnect. `igb_io_resume()` restarts traffic only if the netdev is running and `__IGB_DOWN` is set; otherwise it attaches the device and returns control to firmware ownership handling through `igb_get_hw_control()`.

VF MAC control flows through `igb_ndo_set_vf_mac()` into `igb_set_vf_mac()`. The NDO validates the VF index and either clears `IGB_VF_FLAG_PF_SET_MAC` for an all-zero MAC or sets that flag for a valid unicast MAC. `igb_set_vf_mac()` copies the address to `adapter->vf_data[vf].vf_mac_addresses`, maps the VF to a receive address register from the end of the RAR table, updates `adapter->mac_table[rar_entry]`, and calls `igb_rar_set_index()` to write `E1000_RAL/RAH`.

VF rate limiting is limited to `e1000_82576`. `igb_ndo_set_vf_bw()` rejects min-rate requests, invalid VF indexes, link-down state, negative rates, and rates greater than the current link speed. On success it stores `adapter->vf_rate_link_speed`, records `vf_data[vf].tx_rate`, and writes rate factors through `igb_set_vf_rate_limit()`. `igb_check_vf_rate_limit()` is called on link-up elsewhere; if link speed changed since rates were programmed, it clears all VF rates and rewrites hardware.

`igb_vmm_control()` switches by MAC type. Unsupported or explicitly excluded MACs return early. For 82576 it marks VLAN tags as added in `E1000_DTXCTL`, then falls through to 82580 replication VLAN stripping in `E1000_RPLOLR`, then to i350 handling. If VFs exist, it enables PF loopback, replication, and anti-spoofing; otherwise it disables loopback and replication.

`igb_init_dmac(adapter, pba)` programs DMA coalescing for MACs newer than 82580 when `IGB_FLAG_DMAC` is set, calculating thresholds from packet buffer allocation and `adapter->max_frame_size`, setting `E1000_DMACR`, `E1000_DMCRTRH`, `E1000_DMCTLX`, and `E1000_DMCTXTH`. For i210 and newer, or any enabled DMAC case, it sets `E1000_PCIEMISC_LX_DECISION`. For 82580 it clears that decision bit and disables `E1000_DMACR`.

The I2C byte helpers validate `adapter->i2c_client`, acquire `E1000_SWFW_PHY0_SM` through `hw->mac.ops.acquire_swfw_sync()`, perform SMBus byte read/write, release the semaphore, and translate errors to `E1000_ERR_I2C` or `E1000_ERR_SWFW_SYNC`.

## State And Data Model

The chunk manipulates several shared state domains:

- PCI device state: D0/D3 power state, restored config state, bus mastering, memory BAR enablement, wake enablement, and AER recovery results.
- Netdev state: carrier/device attach-detach, `netif_running()` gating, RTNL serialization for system PM and error recovery, and open/close transitions through `__igb_open()`, `igb_open()`, `igb_close()`, `igb_down()`, and `igb_up()`.
- Hardware ownership and MMIO state: `igb_get_hw_control()`, `igb_reset()`, `hw->hw_addr`, `adapter->io_addr`, and many `rd32()/wr32()/wrfl()` register operations.
- Wake state: `adapter->wol`, runtime link-change wake selection from the previous chunk, `E1000_WUS`, `E1000_WUPL`, `E1000_WUPM`, and generated skb delivery for wake packets.
- VF/SR-IOV state: `adapter->vfs_allocated_count`, `adapter->vf_data[]` fields (`vf_mac_addresses`, `flags`, `tx_rate`, `spoofchk_enabled`, `trusted`, `pf_vlan`, `pf_qos`), `adapter->vf_rate_link_speed`, receive address table slots, and RAR queue/pool steering fields.
- NFC/classifier state: `adapter->nfc_lock`, `adapter->nfc_filter_list`, and `adapter->cls_flower_list`; the exit path erases both lists from hardware, while restore only re-adds `nfc_filter_list` in this chunk.
- I2C state: `adapter->i2c_client` and the firmware/software semaphore bit `E1000_SWFW_PHY0_SM`.
- Driver registration state: static `igb_pm_ops` and `igb_driver` objects connect these callbacks to the kernel subsystems.

## Dependencies

This chunk depends heavily on definitions and helpers outside the line range:

- Previous chunk: `__igb_shutdown()` begins at line 9485 and supplies the shutdown/suspend counterpart for this chunk's PM callbacks. The start of `igb_deliver_wake_packet()` is also before line 9558.
- Earlier `igb_main.c`: `igb_err_handler` declaration object wiring at lines 196-200; module init/exit uses the forward-declared `igb_driver`; `igb_netdev_ops` registers this chunk's VF NDOs; `igb_configure()` calls `igb_nfc_filter_restore()`; `igb_down()` calls `igb_nfc_filter_exit()`; `igb_reset()` calls `igb_init_dmac()`; receive mode setup calls `igb_vmm_control()`; watchdog link-up flow calls `igb_check_vf_rate_limit()`.
- Earlier SR-IOV/VF helpers: `igb_enable_sriov()`, `igb_disable_sriov()`, `igb_ndo_set_vf_vlan()`, `igb_ping_all_vfs()`, `igb_vmdq_set_loopback_pf()`, `igb_vmdq_set_replication_pf()`, `igb_vmdq_set_anti_spoofing_pf()`, and VF reset/mailbox handling are outside this range.
- Core device lifecycle helpers: `igb_probe()`, `igb_remove()`, `igb_open()`, `igb_close()`, `__igb_open()`, `__igb_close()`, `igb_up()`, `igb_down()`, `igb_reset()`, `igb_clear_interrupt_scheme()`, `igb_init_interrupt_scheme()`, and hardware control helpers are external to the chunk.
- Header and hardware dependencies: register macros such as `E1000_WUS`, `E1000_RAH_AV`, `E1000_DMACR_*`, `E1000_RTTBCNRC_*`; adapter structure fields; MAC type enum values; and error codes come from igb/e1000 headers and kernel headers.
- Linux subsystem APIs: PCI PM and AER, netdevice NDOs and skb APIs, runtime PM, RTNL, spinlocks, I2C SMBus, hlist iteration, and module PCI driver registration.

## Risks And Review Notes

- In `__igb_resume()`, `err` is declared as `u32` but stores negative errno values such as `-ENOMEM` from this function and possibly from `__igb_open()`. That pattern can convert negative errors to large unsigned values before returning as `int`; a merged review should confirm whether this is intentional legacy style or a latent error propagation bug.
- `__igb_resume()` returns immediately after `igb_init_interrupt_scheme()` failure without visibly undoing earlier `pci_enable_device_mem()` or partial interrupt resources in this chunk. Cleanup may be handled inside the allocator, but that is cross-chunk.
- Runtime resume skips the RTNL lock in `__igb_resume()`. Correctness depends on runtime PM callers or surrounding netdev lifecycle serialization elsewhere.
- `igb_deliver_wake_packet()` allocates `E1000_WUPM_BYTES` but calls `skb_put(skb, wupl)` before rounding `wupl` up for `memcpy_fromio()`. The code intentionally reads aligned bytes, but it may copy up to the rounded length into skb data beyond the logical skb length. This is bounded by the allocation if `E1000_WUPM_BYTES` accommodates the rounded maximum; that constant relationship is outside the chunk.
- `igb_set_vf_mac()` uses `hw->mac.rar_entry_count - (vf + 1)` without local underflow checks. It relies on VF count and RAR sizing invariants enforced by SR-IOV setup outside this range.
- `igb_ndo_set_vf_mac()` accepts an all-zero MAC and still calls `igb_set_vf_mac()`, so the RAR slot and VF stored MAC become zero while the PF-set flag is cleared. That is documented for libvirt restore behavior but depends on VF reset/mailbox code interpreting it correctly.
- `igb_set_vf_rate_limit()` divides by `tx_rate` only when nonzero. `igb_ndo_set_vf_bw()` bounds `max_tx_rate` against current link speed, but a link-speed mapping of 0 makes nonzero rates invalid and allows zero to disable. The supported speed set is only 100 and 1000 Mbps in `igb_link_mbps()`.
- `igb_ndo_set_vf_spoofchk()` computes `BIT(vf + E1000_DTXSWC_VLAN_SPOOF_SHIFT)`. Safety relies on maximum VF count and shift values staying within the width of the register/`unsigned long` used by `BIT()`.
- `igb_nfc_filter_exit()` erases both ntuple and flower lists, while `igb_nfc_filter_restore()` restores only `nfc_filter_list`. Flower restore may be handled elsewhere or intentionally omitted; this is a visible asymmetry for cross-chunk review.
- I2C helpers ignore `dev_addr`; the selected `i2c_client` already encodes the target device. That is probably consistent with the hardware ops signature, but callers expecting per-call address selection would be surprised.
- `igb_init_dmac()` calculates thresholds using `pba - 6`, `pba - 10`, and `IGB_MIN_TXPBSIZE - (IGB_TX_BUF_4096 + adapter->max_frame_size)` without local underflow protection. Valid PBA/frame-size ranges are established elsewhere.

## Unresolved Cross-Chunk References

- `__igb_shutdown()` and the beginning of `igb_deliver_wake_packet()` are in the immediately preceding chunk and are required for a complete PM/wake-packet story.
- `igb_probe()`, `igb_remove()`, module init/exit, and PCI ID table are outside this chunk but determine when `igb_driver` is registered and what devices reach these callbacks.
- `igb_err_handler` is defined earlier with these callback function pointers; only the callback implementations and final `igb_driver.err_handler` assignment are visible here.
- `igb_netdev_ops` is earlier and links VF NDOs from this chunk with other netdev operations such as VLAN, FDB, XDP, and traffic-class setup.
- The SR-IOV data model and VF count invariants are established by `igb_probe_vfs()`, `igb_enable_sriov()`, `igb_disable_sriov()`, mailbox reset paths, and `igb_ndo_set_vf_vlan()` outside this range.
- The hardware filter semantics behind `igb_add_filter()` and `igb_erase_filter()` are outside this chunk; so are allocation, insertion, deletion, and flower classifier lifecycle rules for the two hlist heads.
- Queue reinitialization correctness depends on `igb_reset_interrupt_capability()`, `igb_init_interrupt_scheme()`, `igb_open()`, and `igb_close()` implementations outside this range, plus the ethtool caller that invokes `igb_reinit_queues()`.
- Register field definitions, MAC type ordering, and adapter structure layouts are outside this chunk. They are necessary to validate DMAC threshold math, RAR pool encoding, spoof-check bit positions, and wake-packet buffer sizing.
