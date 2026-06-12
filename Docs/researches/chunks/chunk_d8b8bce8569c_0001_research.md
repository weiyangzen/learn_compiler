# Chunk Research: chunk_d8b8bce8569c_0001

Source: `sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_hw.c`
Line range: 1-9035

## Scope

This chunk contains the first 9035 lines of the Chelsio T4/T5/T6 hardware support file. It covers low-level register helpers, mailbox command serialization, adapter memory-window access, VPD and flash operations, firmware versioning and upgrade logic, diagnostic register dumps, link capability translation/configuration, global error interrupt handling, RSS/TP/MPS statistics helpers, VI/MAC/queue resource commands, firmware lifecycle commands, port-info reply handling, PCI mode probing, link state initialization, device-ready polling, and the start of serial flash parameter discovery.

The chunk ends inside `t4_get_flash_params()`, so the flash-geometry decode and its callers continue outside this range.

## APIs and Entry Points

### Register, PCI, and Memory Access

- `t4_set_reg_field()` performs read-modify-write updates with a final read flush.
- `t4_read_indirect()` and `t4_write_indirect()` access indirect address/data register pairs sequentially.
- `t4_hw_pci_read_cfg4()` reads PCI configuration space through the adapter PCIe backdoor, with chip-specific `ENABLE` bit handling and T4 `LOCALCFG`.
- `t4_read_pcie_cfg4()` prefers firmware `FW_LDST_CMD` access to PCIe config space and falls back to the hardware backdoor.
- `t4_get_util_window()` and `t4_setup_memwin()` compute/program PCIe memory windows. T4 uses the real BAR0 address; T5/T6 use BAR-relative offsets.
- `t4_memory_rw_init()`, `t4_memory_update_win()`, `t4_memory_rw_residual()`, and `t4_memory_rw()` implement adapter memory reads/writes through PCIe memory windows for EDC/MC/HMA memory types.
- `t4_get_regs_len()` and `t4_get_regs()` expose chip register dump sizing and capture. `t4_get_regs()` uses large T4/T5/T6 range tables and fills a caller buffer with selected MMIO register contents.

### Mailbox and Firmware Command Transport

- `t4_wr_mbox_meat_timeout()` is the central synchronous mailbox transport. It validates command size, rejects commands during PCI channel errors, queues callers on `adap->mlist` under `adap->mbox_lock`, waits for mailbox ownership, writes command flits, waits for firmware ownership to return, copies replies, logs command/reply data through `t4_record_mbox()`, decodes firmware return values, detects firmware assertions, and calls `t4_fatal_err()` on mailbox timeout.
- `t4_wr_mbox_meat()` wraps the timeout variant with `FW_CMD_MAX_TIMEOUT`.
- `t4_report_fw_error()`, `get_mbox_rpl()`, `fw_asrt()`, and `t4_record_mbox()` support mailbox error reporting and command history.
- Many later APIs in this chunk are thin constructors for firmware commands and depend on `t4_wr_mbox*()`.

### VPD, EEPROM, Flash, and Firmware Images

- `t4_eeprom_ptov()` translates physical EEPROM offsets into virtual VPD/EEPROM address layout.
- `t4_seeprom_wp()` toggles serial EEPROM write protection via PCI VPD writes.
- `t4_get_raw_vpd_params()` reads VPD, validates checksum, and extracts ID, serial number, part number, and NA/MAC-address strings.
- `t4_get_vpd_params()` augments raw VPD with firmware-reported core clock.
- `t4_get_pfres()` reads PF/VF resource limits into `adapter->params.pfres`.
- `sf1_read()`, `sf1_write()`, and `flash_wait_op()` are serial flash primitives using `SF_OP_A`/`SF_DATA_A`.
- `t4_read_flash()` reads aligned 32-bit words from flash, with optional byte-oriented big-endian layout.
- `t4_write_flash()` writes one flash page, waits for completion, unlocks flash, and verifies by rereading the whole page.
- Version readers include `t4_get_fw_version()`, `t4_get_bs_version()`, `t4_get_tp_version()`, `t4_get_exprom_version()`, `t4_get_vpd_version()`, `t4_get_scfg_version()`, `t4_get_version_info()`, `t4_dump_version_info()`, and `t4_check_fw_version()`.
- Firmware selection/update helpers include `fw_compatible()`, `should_install_fs_fw()`, `t4_prep_fw()`, `t4_flash_erase_sectors()`, `t4_flash_cfg_addr()`, `t4_fw_matches_chip()`, `t4_load_fw()`, `t4_fw_upgrade()`, `t4_load_phy_fw()`, `t4_phy_fw_ver()`, and `t4_fwcache()`.
- `t4_get_flash_params()` begins at line 8952 and is incomplete in this chunk. Visible code reads JEDEC flash ID, handles a Spansion descriptor, then starts manufacturer-specific size decoding.

### Link and Port Configuration

- Capability conversion helpers translate firmware 16-bit/32-bit caps and driver common-code pause/FEC state: `fwcaps16_to_caps32()`, `fwcaps32_to_caps16()`, `fwcap_to_cc_pause()`, `cc_to_fwcap_pause()`, `fwcap_to_cc_fec()`, `cc_to_fwcap_fec()`, `fwcap_to_speed()`, `fwcap_to_fwspeed()`, and `lstatus_to_fwcap()`.
- `t4_link_acaps()` computes advertised/requested link capabilities from physical caps, requested pause/FEC/autoneg state, and module defaults.
- `t4_link_l1cfg_core()` sends 16-bit or 32-bit L1 config commands depending on `adapter->params.fw_caps_support`; it rejects autoneg enable when the port cannot autonegotiate.
- `t4_restart_aneg()` sends an L1 config command advertising only autoneg restart.
- `t4_handle_get_port_info()` processes firmware port-info replies, updates `struct link_config`, detects module changes, calls OS hooks (`t4_os_portmod_changed()`, `t4_os_link_changed()`), logs link-down reason, and may redo sticky L1 config via `t4_link_l1cfg_ns()`.
- `t4_update_port_info()`, `t4_get_link_params()`, and `t4_handle_fw_rpl()` issue or dispatch port-info handling.
- `init_link_config()` initializes software link state from physical and advertised caps.

### Interrupt Handling

- `struct intr_info` and `t4_handle_intr_status()` implement table-driven interrupt processing: match status bits, optionally log warnings/alerts, call nested handlers, clear handled bits, and return fatal count.
- Module handlers cover PCIe, TP, SGE, CIM, ULP RX/TX, PM TX/RX, CPL switch, LE, MPS, memory controllers/EDC, MA, SMB, NC-SI, XGMAC, and PL.
- `t4_slow_intr_handler()` reads `PL_INT_CAUSE_A` masked by `PL_INT_ENABLE_A`, dispatches per-module handlers, clears global causes, and returns whether a slow interrupt was handled.
- `t4_intr_enable()` enables SGE and PF/global interrupt roots for the current PF. `t4_intr_disable()` disables the top-level interrupt roots and avoids MMIO if the PCI channel is offline.
- Fatal paths consistently call `t4_fatal_err()` after uncorrectable parity/ECC, firmware crash, or severe bus/module errors.

### RSS, TP, MPS, Tracing, and Statistics

- RSS configuration APIs: `t4_chip_rss_size()`, `t4_config_rss_range()`, `t4_config_glbl_rss()`, `t4_config_vi_rss()`, `t4_read_rss()`, `t4_read_rss_key()`, `t4_write_rss_key()`, `t4_read_rss_pf_config()`, `t4_read_rss_vf_config()`, `t4_read_rss_pf_map()`, and `t4_read_rss_pf_mask()`.
- `t4_use_ldst()`, `t4_tp_fw_ldst_rw()`, and `t4_tp_indirect_rw()` prefer firmware LDST access for TP indirect registers when firmware is usable and backdoor access is not forced; otherwise they fall back to raw indirect register access.
- TP indirect readers/writers support PIO, TM PIO, and MIB paths. Statistics helpers read TCP, error, CPL, RDMA, FCoE, USM, MTU, congestion, channel rate, PMTX/PMRX, port, and loopback stats.
- `t4_load_mtus()` programs MTU and congestion-control tables using per-window alpha/beta parameters.
- `t4_set_trace_filter()` and `t4_get_trace_filter()` configure/read MPS trace filters, with chip-specific port fields and single/multiple trace constraints.
- `t4_get_mps_bg_map()` caches firmware-provided or computed MPS buffer-group maps. `t4_get_tp_ch_map()` computes TP ingress channel maps; `t4_get_tp_e2c_map()` queries firmware for E2C maps.

### VI, MAC, and Queue Firmware Resources

- `t4_fwaddrspace_write()`, `t4_mdio_rd()`, and `t4_mdio_wr()` use `FW_LDST_CMD` for firmware address-space and MDIO access.
- `t4_alloc_vi()`/`t4_free_vi()` allocate and free virtual interfaces and return VI IDs, RSS size, VF-valid, VIN, and assigned MACs.
- `t4_set_rxmode()` configures VI MTU, promiscuous, all-multicast, broadcast, VLAN extraction, and optional mirror VI state.
- MAC/MPS filter APIs include exact, raw, and encapsulated/VNI forms: `t4_alloc_mac_filt()`, `t4_free_mac_filt()`, `t4_change_mac()`, `t4_set_addr_hash()`, `t4_alloc_encap_mac_filt()`, `t4_free_encap_mac_filt()`, `t4_alloc_raw_mac_filt()`, and `t4_free_raw_mac_filt()`.
- VI state APIs include `t4_enable_vi_params()`, `t4_enable_vi()`, `t4_enable_pi_params()`, and `t4_identify_port()`.
- Queue teardown APIs include `t4_iq_stop()`, `t4_iq_free()`, `t4_eth_eq_free()`, `t4_ctrl_eq_free()`, and `t4_ofld_eq_free()`.
- `t4_mk_filtdelwr()` builds a firmware filter delete work request for later submission by other code.

### Firmware Lifecycle and Adapter Host Parameters

- `t4_sge_decode_idma_state()` prints chip-specific IDMA state strings and debug registers. Visible code selects T4/T5/T6 tables, then redundantly overrides T6 with T5 strings in the later `is_t4()`/`else` branch.
- `t4_sge_ctxt_flush()` sends LDST context flush for ingress or egress SGE contexts.
- `t4_read_sge_dbqtimers()` queries firmware doorbell queue timer parameters in batches of up to seven.
- `t4_fw_hello()` establishes firmware communication, handles master PF negotiation, retries busy/timeouts, optionally waits for a different master to initialize the device, and returns the master mailbox or an error.
- `t4_fw_bye()`, `t4_early_init()`, `t4_fw_reset()`, `t4_fw_initialize()`, `t4_query_params_rw()`, `t4_query_params()`, `t4_query_params_ns()`, `t4_set_params_timeout()`, `t4_set_params()`, and `t4_cfg_pfvf()` are firmware command constructors for lifecycle, parameter, and PF/VF resource setup.
- `t4_fw_halt()` and `t4_fw_restart()` are internal helpers used by firmware upgrade to stop/restart the microprocessor and handle old firmware that does not understand `PCIE_FW_HALT_F`.
- `t4_fl_pkt_align()` computes ingress free-list packet alignment from SGE padding/packing boundaries.
- `t4_fixup_host_params()` programs host page size, cache-line-sensitive SGE alignment, free-list buffer sizes, and ULP page-size fields.
- `get_pci_mode()` records PCIe link speed and width.
- `t4_wait_dev_ready()` polls `PL_WHOAMI_A` and treats `0xffffffff` and `CIM_PF_NOACCESS` as not ready.

### Diagnostics and Logic Analyzer Dumps

- `t4_cim_read_pif_la()`, `t4_cim_read_ma_la()`, and `t4_ulprx_read_la()` read on-chip logic analyzer buffers.
- `t4_edc_err_read()` prints EDC ECC address/BIST state for T5+ EDC0/EDC1 on memory ECC events.
- Version and stats dump functions use `dev_info()`, `dev_warn()`, `dev_err()`, `dev_alert()`, `CH_WARN()`, and ratelimited logging to report device health.

## Control Flow

- Most exported operations are synchronous firmware commands: build a `t4fw_api.h` command struct, populate big-endian fields with `FW_*` macros, call a mailbox wrapper, and decode reply fields.
- Mailbox control flow serializes all callers with `adap->mlist` and `adap->mbox_lock`, then uses hardware mailbox ownership bits to hand commands to firmware and receive replies. Error paths remove the list entry, log the command, report firmware errors when visible, and may fatal-reset the adapter.
- Firmware preparation chooses between card firmware and filesystem firmware by comparing the card header, driver-compiled header, and optional filesystem header. Firmware upgrade halts firmware, writes flash, clears flash config, restarts firmware, and refreshes devlog params.
- Flash writes require write-enable, page write, status polling, unlock, and readback verification. Erase loops sector by sector and stops on first failure.
- Memory-window reads/writes compute the logical memory offset, derive the current window aperture and offset, program the PCIe window, transfer 32-bit words, move the window at aperture boundaries, and optionally handle residual bytes.
- Link handling branches by firmware 16-bit vs 32-bit port-info API, normalizes into 32-bit capability state, updates module and link configuration, and calls OS hooks only after visible changes.
- Slow interrupt handling fans out from PL global interrupt bits into per-module handlers. Per-module handlers generally read cause registers, log each matching bit through tables, clear causes, and call `t4_fatal_err()` for fatal masks.
- RSS/TP indirect paths try firmware LDST only when `CXGB4_FW_OK` is set and `use_bd` is false; otherwise they use raw indirect access registers.
- VI/MAC/filter commands batch arrays where firmware supports multiple entries; exact MAC allocation tolerates `-FW_ENOMEM` and returns the number successfully installed.

## State and Data Mutated

- `adapter->flags`: `CXGB4_FW_OK` is cleared on firmware-reported errors and around firmware flashing, then restored after upgrade attempts.
- `adapter->mbox_log`: circular command log cursor, sequence number, timestamps, command flits, access time, and execution time are updated for mailbox commands and replies.
- `adapter->mlist`: mailbox waiter list is mutated under `adapter->mbox_lock`.
- `adapter->params`: firmware/bootstrap/TP/expansion ROM/VPD/serial config versions, VPD fields, PF resources, flash size/sector count, firmware caps support, port vector, architecture parameters, MPS buffer-group cache, and related feature flags are read or updated.
- `adapter->t4_bar0`: set during T4 memory-window base discovery.
- `adapter->pf`, `adapter->mbox`, `adapter->use_bd`, `adapter->pdev`, and `adapter->pdev_dev` drive firmware command routing, access method choice, PCI readiness, and logging.
- `struct port_info`: port type, module type, port IDs, tx channel, local port, VI ID, and `link_cfg` fields are read/written by port-info and enable paths.
- `struct link_config`: physical caps, default advertised caps, current advertised caps, requested/current pause and FEC, speed caps, current speed, autoneg state, link status, partner caps, link-down reason, new-module flag, and redo-L1 flag are mutated.
- Hardware registers: numerous MMIO registers across PCIe, CIM, SGE, TP, MPS, PM, ULP, LE, MA, MC/EDC, flash, EEPROM/VPD, and PL are read/written.
- Flash/EEPROM persistent state can be modified by firmware flashing, config clearing, boot image operations outside this chunk, VPD write-protect toggling, and PHY firmware load to adapter memory/PHY.

## Dependencies

- Local headers: `cxgb4.h`, `t4_regs.h`, `t4_values.h`, `t4fw_api.h`, and `t4fw_version.h` define adapter data structures, register offsets, bitfield macros, firmware command layouts, constants, and version floors.
- Linux APIs: PCI config/VPD helpers, PCIe capability helpers, delay/sleep functions, endian conversions, list/spinlock primitives, vmalloc/vfree, logging, string trimming, Ethernet address helpers, and ratelimit helpers.
- Cross-file driver hooks and helpers visible by name but not defined here include `t4_read_reg*()`, `t4_write_reg*()`, `t4_fatal_err()`, `t4_db_full()`, `t4_db_dropped()`, `t4_os_portmod_changed()`, `t4_os_link_changed()`, `t4_is_inserted_mod_type()`, `t4_link_l1cfg_ns()`, `hash_mac_addr()`, `for_each_port()`, and `adap2pinfo()`.
- Firmware contract dependency is high: most resource, link, parameter, LDST, MDIO, PF/VF, VI, RSS, and queue operations depend on firmware command opcodes and return-value semantics.
- Hardware-generation branching depends on `is_t4()`, `is_t5()`, `is_t6()`, `CHELSIO_CHIP_VERSION()`, and release/capability macros.

## Risks and Edge Cases

- Mailbox commands can block until timeout. On timeout, the code reports the command, checks firmware error state, calls `t4_fatal_err()`, and returns `-ETIMEDOUT` or `-ENXIO`; callers must be prepared for adapter-fatal side effects.
- `t4_wr_mbox_meat_timeout()` uses negative timeouts to force non-sleeping behavior. Misuse in sleep-required contexts may busy-wait with `mdelay()`.
- Firmware command size must be 16-byte aligned and no larger than `MBOX_LEN`; violations return `-EINVAL`.
- Memory-window access requires 32-bit-aligned adapter addresses and host buffers. Residual-byte write logic depends on local word layout and should be treated carefully on endian-sensitive paths.
- `t4_read_flash()` rejects unaligned and out-of-range reads based on `adapter->params.sf_size`; callers must ensure flash geometry has been discovered.
- `t4_write_flash()` verifies by comparing the written range inside a reread page. A transient read failure or byte-orientation mismatch surfaces as write failure.
- Firmware image load validates size multiple, header length, chip match, max size, and checksum. It writes an invalid version first so interrupted flashing leaves a visibly bad firmware version.
- `t4_prep_fw()` may upgrade card firmware only in `DEV_STATE_UNINIT`; otherwise incompatible card firmware is fatal to initialization.
- `t4_load_phy_fw()` locks `win0_lock` around `t4_memory_rw()` and depends on firmware returning a memory type/address encoded in a parameter value.
- Interrupt handlers assume register read/write side effects are safe in interrupt context and often fatal-reset the adapter on parity/ECC events.
- `t4_sge_decode_idma_state()` has apparent T6 decode handling risk: after switch-selecting T6 strings, a later `if (is_t4()) ... else ...` assigns T5 strings for all non-T4 chips.
- `t4_handle_fw_rpl()` searches ports by `tx_chan`, but does not visibly handle a no-match case before calling `t4_handle_get_port_info(pi, rpl)`; this depends on firmware only sending valid channels or on `for_each_port()` leaving a valid `pi`.
- Capability validation in `t4_link_acaps()` returns `-EINVAL` despite return type `fw_port_cap32_t`; callers treat it as a capability bitmask and later as a firmware field. The negative value is later sent unless the bitmask check is understood as impossible or accepted by caller logic.
- Exact MAC allocation treats `-FW_ENOMEM` as partial success and returns installed count; callers must inspect returned indices for `0xffff` and optional hash fallback.
- The chunk ends while `t4_get_flash_params()` is decoding manufacturer `0x9d`, so unsupported-flash handling, `found:` label behavior, and final return semantics are unresolved here.

## Unresolved Cross-Chunk References

- `t4_get_flash_params()` continues beyond line 9035. Need the next chunk to complete flash manufacturer decoding, final `sf_size`/`sf_nsec` assignment, logging, and error return paths.
- Later initialization functions likely call `t4_get_flash_params()`, `init_link_config()`, `get_pci_mode()`, and `t4_wait_dev_ready()`; those call sites are outside this chunk.
- `t4_load_cfg()` is called by `t4_fw_upgrade()` but not defined in this chunk, so firmware configuration clearing semantics are unresolved.
- `t4_link_l1cfg_ns()` is called from `t4_handle_get_port_info()` but is not defined here; its wrapper behavior around `t4_link_l1cfg_core()` is cross-chunk.
- OS-specific hooks (`t4_os_link_changed()`, `t4_os_portmod_changed()`) and fatal/error recovery (`t4_fatal_err()`) are external to this chunk.
- Register accessor implementations and adapter structure definitions are in included headers or other files, not in this chunk.
- Boot configuration and later flash loaders, hinted by functions after line 9035 in the file, are outside this report's range.
