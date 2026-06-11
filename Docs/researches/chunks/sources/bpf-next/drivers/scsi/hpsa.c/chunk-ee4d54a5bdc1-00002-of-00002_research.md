## `sources/bpf-next/drivers/scsi/hpsa.c`

Purpose: this chunk covers late-stage HPSA controller setup/teardown for performant and I/O accelerator modes, SAS transport object management, SAS transport callbacks, PCI driver module registration, and compile-time ABI/layout checks for hardware-facing structs.

Important symbols/configuration:
- `hpsa_alloc_ioaccel1_cmd_and_bft()` / `hpsa_free_ioaccel1_cmd_and_bft()` allocate/free DMA-coherent ioaccel1 command blocks plus a block fetch table.
- `hpsa_alloc_ioaccel2_cmd_and_bft()` / `hpsa_free_ioaccel2_cmd_and_bft()` do the same for ioaccel2 and additionally manage SG chain blocks via `hpsa_allocate_ioaccel2_sg_chain_blocks()` / `hpsa_free_ioaccel2_sg_chain_blocks()`.
- `hpsa_put_ctlr_into_performant_mode()` checks `hpsa_simple_mode`, reads `TransportSupport`, allocates accelerator resources if supported, sets reply queues, allocates `blockFetchTable`, and calls `hpsa_enter_performant_mode()`.
- `hpsa_free_performant_mode()` releases block fetch table, reply queues, and ioaccel resources.
- `hpsa_drain_accel_commands()` scans `h->cmd_pool`, detects `CMD_IOACCEL1` / `CMD_IOACCEL2`, and sleeps until accelerated commands drain.
- SAS helpers allocate/free `hpsa_sas_node`, `hpsa_sas_port`, and `hpsa_sas_phy`, attach SAS phys/rphys, and link devices through `device->sas_port`.
- `hpsa_sas_transport_functions` provides the SAS transport callback table.
- `hpsa_init()` attaches SAS transport and registers `hpsa_pci_driver`; `hpsa_cleanup()` unregisters PCI and releases SAS transport.
- `verify_offsets()` uses `BUILD_BUG_ON(offsetof(...))` to enforce hardware ABI offsets for `raid_map_data`, `io_accel2_cmd`, and `io_accel1_cmd`.

Dependencies:
- Linux PCI, DMA, SCSI, and SAS transport APIs: `pci_register_driver`, `dma_alloc_coherent`, `sas_attach_transport`, `sas_port_alloc_num`, `sas_phy_alloc`, `sas_rphy_add`, etc.
- Kernel memory/list primitives: `kmalloc`, `kfree`, `kzalloc_obj`, `INIT_LIST_HEAD`, `list_add_tail`, `list_del`, `list_for_each_entry_safe`.
- MMIO/config access helpers/macros visible here: `readl`, `writel`, `CFGTBL_Trans_io_accel1`, `CFGTBL_Trans_io_accel2`, `PERFORMANT_MODE`.
- Driver-private state in `struct ctlr_info`, `struct CommandList`, `struct hpsa_scsi_dev_t`, and SAS wrapper structs.

Integration role:
- This code bridges controller capability discovery with runtime queue/accelerator allocation before performant mode is enabled.
- The SAS section exposes HPSA-managed devices to the kernel SAS transport layer, mapping controller/device SAS addresses into `sas_port`, `sas_phy`, and `sas_rphy` objects.
- Module entry/exit integrates the file with kernel driver probing through PCI registration and SAS transport registration.

Risks:
- Resource unwinding is complex: performant-mode setup allocates several independent DMA and heap objects, so cleanup labels must stay synchronized with allocation order.
- DMA command pool alignment is hardware-sensitive; the `BUILD_BUG_ON` alignment checks are critical.
- `hpsa_drain_accel_commands()` manipulates command refcounts while polling all commands; correctness depends on `cmd_free()` and refcount semantics defined elsewhere.
- Several SAS callbacks are stubs returning success or fixed errors, so management tooling may see limited SAS functionality.
- `verify_offsets()` indicates strict binary layout coupling to firmware/hardware; struct edits can silently break hardware ABI unless these checks are preserved.

Study notes:
- Start with `hpsa_put_ctlr_into_performant_mode()` to understand allocation order and fallback behavior.
- Compare ioaccel1 vs ioaccel2 allocation paths: ioaccel2 adds SG chain block management and has a different command alignment/struct layout.
- Trace SAS lifecycle through `hpsa_add_sas_host()`, `hpsa_add_sas_device()`, `hpsa_remove_sas_device()`, and `hpsa_delete_sas_host()`.
- Treat `verify_offsets()` as documentation of the device-facing wire format; it is as important as runtime logic for this driver chunk.
