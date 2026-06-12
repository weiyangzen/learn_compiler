# Chunk Research: chunk_7ab5c23d3539_0002

Source path: `sources/linux/drivers/scsi/hpsa.c`
Line range: 9317-10006

## Scope

This chunk is the closing portion of the `hpsa.c` source file. It starts in the tail of `hpsa_enter_performant_mode()`'s ioaccel2 block-fetch-table setup, then defines allocator/free helpers for ioaccel command pools, performant-mode setup and teardown, ioaccel command draining, SAS transport object management, the driver's SAS transport callback table, module init/exit registration, and compile-time layout checks for controller command/data structures.

The chunk owns two major runtime areas:

- Controller performant/ioaccel mode resource management for reply queues, block fetch tables, and ioaccel command pools.
- SAS transport integration for exposing the HPSA controller and its discovered devices through Linux SAS transport objects.

The range also contains the final module entry points and `module_init()`/`module_exit()` declarations.

## APIs And Data Defined

- `hpsa_free_ioaccel1_cmd_and_bft(struct ctlr_info *h)` releases the ioaccel1 coherent command pool and ioaccel1 block fetch table, then nulls `h->ioaccel_cmd_pool`, `h->ioaccel_cmd_pool_dhandle`, and `h->ioaccel1_blockFetchTable`.
- `hpsa_alloc_ioaccel1_cmd_and_bft(struct ctlr_info *h)` reads `h->cfgtable->io_accel_max_embedded_sg_count`, clamps it to `IOACCEL1_MAXSGENTRIES`, checks `struct io_accel1_cmd` alignment with `BUILD_BUG_ON`, allocates `h->ioaccel_cmd_pool` with `dma_alloc_coherent()`, allocates `h->ioaccel1_blockFetchTable` with `kmalloc()`, zeroes the command pool, and returns `0` or `-ENOMEM`.
- `hpsa_free_ioaccel2_cmd_and_bft(struct ctlr_info *h)` releases ioaccel2 SG chain blocks through `hpsa_free_ioaccel2_sg_chain_blocks()`, releases `h->ioaccel2_cmd_pool`, and frees `h->ioaccel2_blockFetchTable`.
- `hpsa_alloc_ioaccel2_cmd_and_bft(struct ctlr_info *h)` mirrors the ioaccel1 allocation path for `struct io_accel2_cmd`, clamps to `IOACCEL2_MAXSGENTRIES`, allocates ioaccel2 SG chain blocks with `hpsa_allocate_ioaccel2_sg_chain_blocks()`, and cleans up on any failure.
- `hpsa_free_performant_mode(struct ctlr_info *h)` is the aggregate teardown for allocations made by `hpsa_put_ctlr_into_performant_mode()`: `h->blockFetchTable`, reply queues, ioaccel1 resources, and ioaccel2 resources.
- `hpsa_put_ctlr_into_performant_mode(struct ctlr_info *h)` is the main performant-mode setup entry point. It checks `hpsa_simple_mode`, reads `TransportSupport`, conditionally allocates ioaccel resources, allocates one DMA reply queue per MSI-X vector or one queue without MSI-X, allocates the standard `blockFetchTable`, and calls `hpsa_enter_performant_mode()`.
- `is_accelerated_cmd(struct CommandList *c)` identifies `CMD_IOACCEL1` and `CMD_IOACCEL2`.
- `hpsa_drain_accel_commands(struct ctlr_info *h)` scans every `CommandList` in `h->cmd_pool`, temporarily increments the command refcount, counts allocated accelerated commands, frees the temporary reference with `cmd_free()`, and sleeps until no accelerated command remains allocated.
- SAS object helpers are defined for allocation, registration, lookup, and teardown: `hpsa_alloc_sas_phy()`, `hpsa_free_sas_phy()`, `hpsa_sas_port_add_phy()`, `hpsa_sas_port_add_rphy()`, `hpsa_alloc_sas_port()`, `hpsa_free_sas_port()`, `hpsa_alloc_sas_node()`, `hpsa_free_sas_node()`, and `hpsa_find_device_by_sas_rphy()`.
- Controller/device SAS entry points are defined: `hpsa_add_sas_host()`, `hpsa_delete_sas_host()`, `hpsa_add_sas_device()`, and `hpsa_remove_sas_device()`.
- SAS transport callbacks are defined: `hpsa_sas_get_linkerrors()`, `hpsa_sas_get_enclosure_identifier()`, `hpsa_sas_get_bay_identifier()`, `hpsa_sas_phy_reset()`, `hpsa_sas_phy_enable()`, `hpsa_sas_phy_setup()`, `hpsa_sas_phy_release()`, and `hpsa_sas_phy_speed()`.
- `hpsa_sas_transport_functions` binds those callbacks into a `struct sas_function_template`.
- `hpsa_init()` attaches the SAS transport template with `sas_attach_transport()` and registers the PCI driver with `pci_register_driver()`.
- `hpsa_cleanup()` unregisters the PCI driver and releases the SAS transport template.
- `verify_offsets()` uses `BUILD_BUG_ON(offsetof(...))` checks to pin ABI/hardware layout offsets for `struct raid_map_data`, `struct io_accel2_cmd`, and `struct io_accel1_cmd`.

## Control Flow

The performant-mode setup flow is:

1. `hpsa_put_ctlr_into_performant_mode()` returns immediately in module `hpsa_simple_mode` or when `TransportSupport` does not advertise `PERFORMANT_MODE`.
2. If ioaccel1 is supported, it allocates the ioaccel1 command pool and block fetch table. Otherwise, if ioaccel2 is supported, it allocates the ioaccel2 command pool, block fetch table, and optional ioaccel2 SG chain blocks.
3. It sets `h->nreply_queues` from `h->msix_vectors` or falls back to one queue, refreshes `h->max_commands`, derives `h->reply_queue_size`, and allocates DMA reply queue buffers.
4. It allocates the standard performant-mode `h->blockFetchTable`.
5. It calls `hpsa_enter_performant_mode()`, whose tail in this chunk maps and programs ioaccel2 BFT2 registers when ioaccel2 is active, rings `SA5_DOORBELL`, waits for `hpsa_wait_for_mode_change_ack()`, and returns `0` or `-ENODEV`.
6. Any failure unwinds through `clean2`/`clean1`, freeing the standard block fetch table, reply queues, and both ioaccel resource sets.

The ioaccel drain flow is a polling loop used after accelerator path state/configuration changes. Each pass walks `h->nr_cmds`, obtains a temporary reference with `atomic_inc_return(&c->refcount)`, treats `refcount > 1` as "command allocated", counts the allocated commands whose `cmd_type` is ioaccel1/ioaccel2, drops the temporary reference through `cmd_free()`, and sleeps for 100 ms if any accelerated commands are still outstanding.

The SAS host setup flow is:

1. `hpsa_add_sas_host()` allocates an `hpsa_sas_node` parented by `h->scsi_host->shost_dev`.
2. It allocates a SAS port for `h->sas_address`.
3. It allocates one SAS phy with the port's next phy index.
4. It initializes and registers the phy with `hpsa_sas_port_add_phy()`.
5. On success, it stores the node in `h->sas_host`; on failure, it unwinds the partially created SAS objects.

The SAS device setup flow allocates a SAS port for `device->sas_address`, allocates an end-device rphy with `sas_end_device_alloc()`, stores cross-links in `hpsa_sas_port->rphy` and `device->sas_port`, initializes the rphy identify data, and calls `sas_rphy_add()`. Removal frees the saved SAS port and clears `device->sas_port`.

Module lifecycle is straightforward: init attaches SAS transport first, then registers the PCI driver; if PCI registration fails, SAS transport is released. Exit unregisters PCI first, then releases SAS transport.

## State And Data Effects

- `h->ioaccel_maxsg` is overwritten from firmware config table data and clamped by the selected ioaccel mode.
- `h->ioaccel_cmd_pool`, `h->ioaccel_cmd_pool_dhandle`, `h->ioaccel1_blockFetchTable`, `h->ioaccel2_cmd_pool`, `h->ioaccel2_cmd_pool_dhandle`, and `h->ioaccel2_blockFetchTable` are allocated and freed here.
- `hpsa_free_ioaccel2_cmd_and_bft()` also affects `h->ioaccel2_cmd_sg_list` through the external SG-chain free helper.
- `h->nreply_queues`, `h->reply_queue_size`, and each `h->reply_queue[i]` buffer's `head`, `busaddr`, `size`, `wraparound`, and `current_entry` are initialized for performant mode.
- `h->blockFetchTable` is allocated here and consumed by `hpsa_enter_performant_mode()` to program controller block-fetch registers.
- The tail of `hpsa_enter_performant_mode()` in this chunk sets `h->ioaccel2_bft2_regs` from a remapped PCI MMIO region and writes BFT2 values to that region.
- SAS setup mutates list heads and list entries in `hpsa_sas_node`, `hpsa_sas_port`, and `hpsa_sas_phy`; stores `h->sas_host`; sets `device->sas_port`; and sets `hpsa_sas_phy->added_to_port` once the phy is on the port list.
- SAS identify data is populated with SAS address, device type, STP initiator/target protocol bits, and unknown link rates.
- `hpsa_sas_get_enclosure_identifier()` returns `sd->eli` through the caller's `identifier` pointer after resolving the `sas_rphy` back to an HPSA device.
- `hpsa_sas_transport_template` is globally assigned by `hpsa_init()` and released in both the init failure path and module cleanup.

## Dependencies

- Firmware/config-table MMIO fields: `h->cfgtable->TransportSupport`, `io_accel_max_embedded_sg_count`, `io_accel_request_size_offset`, and performant-mode fields programmed by the preceding part of `hpsa_enter_performant_mode()`.
- PCI/MMIO helpers and constants: `readl()`, `writel()`, `remap_pci_mem()`, `pci_resource_start()`, `SA5_DOORBELL`, `CFGTBL_ChangeReq`, `PERFORMANT_MODE`, `CFGTBL_Trans_io_accel1`, `CFGTBL_Trans_io_accel2`, and related transport flags.
- DMA/memory allocation APIs: `dma_alloc_coherent()`, `dma_free_coherent()`, `kmalloc()`, `kfree()`, and local `kzalloc_obj()` allocation macros.
- External HPSA helpers defined outside this chunk: `hpsa_free_ioaccel2_sg_chain_blocks()`, `hpsa_allocate_ioaccel2_sg_chain_blocks()`, `hpsa_get_max_perf_mode_cmds()`, `hpsa_free_reply_queues()`, `hpsa_enter_performant_mode()`'s earlier body, `hpsa_wait_for_mode_change_ack()`, `hpsa_find_cfg_addrs()`, `calc_bucket_map()`, `cmd_free()`, `shost_to_hba()`, and `phy_to_shost()`.
- Command/data structures and fields from headers or earlier source: `struct ctlr_info`, `struct CommandList`, `struct hpsa_scsi_dev_t`, `struct hpsa_sas_node`, `struct hpsa_sas_port`, `struct hpsa_sas_phy`, `struct io_accel1_cmd`, `struct io_accel2_cmd`, and `struct raid_map_data`.
- Linux SAS transport APIs: `sas_attach_transport()`, `sas_release_transport()`, `sas_phy_alloc()`, `sas_phy_add()`, `sas_phy_free()`, `sas_phy_delete()`, `sas_port_alloc_num()`, `sas_port_add()`, `sas_port_add_phy()`, `sas_port_delete_phy()`, `sas_port_delete()`, `sas_port_free()`, `sas_end_device_alloc()`, `sas_rphy_add()`, and `sas_rphy_free()`.
- Linux driver registration APIs: `pci_register_driver()`, `pci_unregister_driver()`, `module_init()`, and `module_exit()`.
- Callers outside this chunk include PCI init/shutdown paths for `hpsa_put_ctlr_into_performant_mode()` and `hpsa_free_performant_mode()`, event handling for `hpsa_drain_accel_commands()`, SCSI/device table adjustment for SAS device add/remove, and controller removal for SAS host deletion.

## Risks And Invariants

- Ioaccel command structures must remain aligned to their hardware-required command-list alignment. The `BUILD_BUG_ON(sizeof(...) % IOACCEL*_COMMANDLIST_ALIGNMENT)` checks prevent layout drift that would corrupt hardware address/tag interpretation.
- Allocation unwind depends on the free helpers being idempotent for partially initialized state. The helpers explicitly null most freed pointers, which protects repeated teardown paths.
- `hpsa_put_ctlr_into_performant_mode()` allocates ioaccel resources before reply queues. Any new failure path added between those stages must continue to release both ioaccel mode variants safely.
- `hpsa_free_performant_mode()` does not unmap `h->ioaccel2_bft2_regs` in this chunk. Whether that mapping is intentionally persistent or freed elsewhere is unresolved from this slice.
- The ioaccel1/ioaccel2 selection is `if ... else if`, so a controller advertising both flags takes the ioaccel1 allocation path in this function. That matches the local control flow but should be kept consistent with the earlier `hpsa_enter_performant_mode()` access-method selection.
- `hpsa_drain_accel_commands()` relies on `atomic_inc_return()` plus `cmd_free()` as a safe transient reference protocol over every command slot. If the refcount semantics change outside this chunk, this polling loop could either miss active commands or free a reference incorrectly.
- The drain loop has no timeout. If an accelerated command never drains, the caller can sleep indefinitely in 100 ms intervals.
- SAS free ordering is significant: phys are detached/deleted before their port is deleted, and rphys must be freed through the libsas lifetime API on setup failure.
- `hpsa_free_sas_phy()` unconditionally calls `sas_port_delete_phy()` before checking `added_to_port`; this assumes a phy passed to that helper reached a state where libsas tolerates deletion from the port.
- `hpsa_add_sas_device()` assigns `device->sas_port` before `sas_rphy_add()` succeeds, then clears it on failure. Any future failure path between assignment and cleanup must preserve that invariant.
- `hpsa_find_device_by_sas_rphy()` scans `h->dev[]` without taking `h->devlock` in this chunk. Safety depends on SAS transport callback context and surrounding device-table lifetime rules outside this slice.
- The SAS callbacks are mostly stubs. Link errors, bay identifier, reset, enable, setup, release, and speed programming do not perform hardware operations; user-visible SAS transport behavior is intentionally limited here.
- `verify_offsets()` is marked unused but still compiled; its `BUILD_BUG_ON` checks are compile-time hardware ABI guards for packed structures. Any struct reordering or padding change that violates these offsets must be treated as a hardware contract break, not cosmetic churn.

## Unresolved Cross-Chunk References

- Lines before 9317 contain most of `hpsa_enter_performant_mode()`, including access-method selection, standard BFT programming, reply queue register programming, ioaccel1 command preinitialization, and the start of the ioaccel2 BFT2 setup that this chunk finishes.
- The definitions and lifetime of `h->ioaccel2_bft2_regs` mapping are only partially visible; this chunk maps and writes it but does not show an unmap path.
- The allocation/free behavior for ioaccel2 SG chain blocks is defined earlier around `hpsa_allocate_ioaccel2_sg_chain_blocks()` and `hpsa_free_ioaccel2_sg_chain_blocks()`.
- Reply queue teardown is delegated to `hpsa_free_reply_queues()` outside this chunk.
- Refcount correctness in `hpsa_drain_accel_commands()` depends on `cmd_free()`, command allocation paths, and completion paths outside this range.
- SAS host/device entry points are called by scan, add/remove, and PCI removal paths outside this chunk; locking and lifetime guarantees for `h->dev[]`, `device->sas_port`, and `h->sas_host` must be confirmed there.
- `phy_to_shost()` and `shost_to_hba()` resolution for SAS callbacks is outside this chunk; this slice only shows the final lookup from `sas_rphy` to `hpsa_scsi_dev_t`.
- The PCI driver object `hpsa_pci_driver`, SCSI host template setup, and assignment of `sh->transportt = hpsa_sas_transport_template` are defined earlier.
- Struct definitions for `raid_map_data`, `io_accel1_cmd`, and `io_accel2_cmd` are outside this chunk, while their required member offsets are asserted here.
