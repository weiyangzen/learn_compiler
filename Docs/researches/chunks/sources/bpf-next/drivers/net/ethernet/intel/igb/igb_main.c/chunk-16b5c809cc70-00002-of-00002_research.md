## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb_main.c`

Partial view of the Intel `igb` Ethernet driver focused on power management, PCI error recovery, SR-IOV VF controls, receive address register programming, DMA coalescing, I2C helpers, queue reinitialization, NFC filter restore/teardown, and driver registration.

Important symbols and behavior:

- `igb_deliver_wake_packet()` reads wake packet metadata from `E1000_WUPL`, copies up to `E1000_WUPM_BYTES` from MMIO wake-packet memory, wraps it in an skb, and injects it with `netif_rx()`.
- `igb_suspend()`, `igb_resume()`, `igb_runtime_suspend()`, `igb_runtime_resume()`, and `igb_runtime_idle()` implement system and runtime PM around `__igb_shutdown()` / `__igb_resume()`.
- `__igb_resume()` restores PCI state, enables MMIO, reallocates interrupt/queue resources, resets hardware, reclaims firmware control, handles wake packets via `E1000_WUS`, and reopens the netdev if running.
- `igb_shutdown()` powers the device down to `PCI_D3hot` during system poweroff and preserves wake capability.
- `igb_pci_sriov_configure()` enables/disables SR-IOV when `CONFIG_PCI_IOV` is present.
- PCI AER handlers `igb_io_error_detected()`, `igb_io_slot_reset()`, and `igb_io_resume()` detach, quiesce, reset, restore MMIO state, and restart traffic after PCI errors.
- `igb_rar_set_index()` writes MAC table entries into hardware `RAL/RAH` receive address registers, handling valid-address, source-address, queue steering, pool, and hardware-generation differences.
- VF management helpers include `igb_set_vf_mac()`, `igb_ndo_set_vf_mac()`, `igb_ndo_set_vf_bw()`, `igb_ndo_set_vf_spoofchk()`, `igb_ndo_set_vf_trust()`, and `igb_ndo_get_vf_config()`.
- `igb_vmm_control()` configures VMDq/virtualization behavior including VLAN replication, loopback, replication, and anti-spoofing depending on MAC type and VF count.
- `igb_init_dmac()` configures DMA coalescing registers for newer MACs and disables/adjusts behavior on `e1000_82580`.
- `igb_read_i2c_byte()` and `igb_write_i2c_byte()` perform SMBus byte operations through `adapter->i2c_client`, guarded by software/firmware sync.
- `igb_reinit_queues()` closes the device if running, resets interrupt capability, rebuilds interrupt scheme, and reopens if needed.
- `igb_nfc_filter_exit()` and `igb_nfc_filter_restore()` erase/re-add NFC filter rules under `adapter->nfc_lock`.
- The chunk ends with `_DEFINE_DEV_PM_OPS(igb_pm_ops, ...)` and `struct pci_driver igb_driver`, wiring probe/remove, PM, shutdown, SR-IOV, and PCI error handlers.

Dependencies and integration role:

- Depends heavily on Linux PCI, netdev, PM runtime, SR-IOV, AER, I2C/SMBus, skb, spinlock, and MMIO register APIs.
- Hardware access flows through `rd32()`, `wr32()`, `wrfl()`, register constants such as `E1000_WUS`, `E1000_RAL`, `E1000_RAH`, `E1000_DMACR`, and adapter/hardware structs.
- Integrates with netdevice lifecycle through `netif_running()`, `__igb_open()`, `igb_open()`, `igb_close()`, `igb_up()`, `igb_down()`, `netif_device_attach()`, and `netif_device_detach()`.
- VF controls are exposed through netdev operations elsewhere, with this chunk providing the implementation backing MAC, bandwidth, spoof-check, trust, and VF config reporting.

Risks and sharp edges:

- Resume and error-recovery paths allocate interrupt/queue resources; failure returns can leave device partially restored unless surrounding code handles cleanup.
- VF index validation checks upper bounds but visible code does not check negative `vf` values before array indexing in several helpers.
- `igb_rar_set_index()` casts MAC address bytes to `__le32` / `__le16`; correctness depends on alignment assumptions and the documented endian behavior.
- Wake packet copy rounds length up to 32-bit alignment after skb length is set; allocation size is fixed to `E1000_WUPM_BYTES`, limiting overrun risk if register constants match hardware.
- NFC filter erase/add loops occur while holding `nfc_lock`; helper behavior must be lock-safe.
- Rate limiting is hardware-specific and only supports `e1000_82576`; link speed changes disable stored VF rates.

Study notes:

- This chunk is a good map of how `igb` coordinates device lifecycle across suspend/resume, runtime PM, shutdown, and PCI AER.
- SR-IOV support is split between software VF state in `adapter->vf_data` and direct hardware register programming.
- Hardware-generation switches are central: many features differ across `82575`, `82576`, `82580`, `i350`, `i354`, `i210`, and `i211`.
- The final `pci_driver` registration shows this file’s role as the main integration point between Linux PCI driver core and the adapter-specific implementation.
