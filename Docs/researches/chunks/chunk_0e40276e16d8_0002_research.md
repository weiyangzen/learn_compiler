# Chunk Research: chunk_0e40276e16d8_0002

Source: `sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_hw.c`
Line range: 9036-10774

## Scope

This chunk covers the tail of flash-part size discovery and a set of hardware/firmware helper APIs for Chelsio T4/T5/T6 adapters. The code initializes adapter cached parameters, disables hardware in emergency paths, calculates BAR2 SGE queue register mappings, reads device-log/SGE/TP/port state, accesses CIM/TP debug capture buffers, monitors SGE ingress DMA stalls, and writes configuration, boot, bootcfg, ACL, I2C, SGE-context, and scheduler commands through firmware mailboxes or direct registers.

## APIs and Responsibilities

- `t4_get_flash_params()` tail, lines 9036-9103: decodes several serial flash vendor density IDs, falls back to 4 MB for unknown parts, stores `adap->params.sf_size` and `adap->params.sf_nsec`, and warns if below `FLASH_MIN_SIZE`.
- `t4_prep_adapter()`, lines 9113-9193: populates early adapter software state from PCI mode, flash parameters, PCI device ID, and PL revision. It selects T4/T5/T6 architecture constants such as SGE doorbell flags, MPS TCAM/replacement sizes, channel count, PM stat count, VF count, and congestion-map encoding, then sets debug-safe defaults for one port and a 50 MHz core clock before programming PCIe completion timeout.
- `t4_shutdown_adapter()`, lines 9207-9225: emergency shutdown path which disables interrupts, disables debug GPIO, clears per-port `SIGNAL_DET`, and disables global SGE operation.
- `t4_bar2_sge_qregs()`, lines 9253-9315: computes BAR2 page offset and BAR2 queue ID for an absolute SGE queue, using cached SGE host page size and queues-per-page fields. It rejects kernel-mode BAR2 SGE queue registers on T4.
- `t4_init_devlog_params()`, lines 9324-9369: initializes `adap->params.devlog` from a newer per-PF register if present, otherwise sends `FW_DEVLOG_CMD` through the adapter mailbox.
- `t4_init_sge_params()`, lines 9377-9400: caches per-PF SGE host page size, egress queues per page, and ingress queues per page.
- `t4_init_tp_params()`, lines 9409-9506: caches TP timer resolutions, default modq-to-channel mapping, filter mode/mask, ingress config, T6 encapsulation support, compressed filter tuple shift positions, VNIC semantics, and hash filter mask.
- `t4_filter_field_shift()`, lines 9517-9561: derives a selected compressed filter field bit offset by summing widths of lower-order enabled fields in `params.tp.vlan_pri_map`.
- `t4_init_rss_mode()`, lines 9563-9584: reads each port VI RSS configuration via `FW_RSS_VI_CONFIG_CMD` and stores `port_info.rss_mode`.
- `t4_init_portinfo()`, lines 9600-9694: negotiates 16-bit vs 32-bit firmware port capability support, gets port info, allocates a VI, fills VI/routing/link fields in `struct port_info`, and initializes link configuration.
- `t4_port_init()`, lines 9696-9715: iterates active ports in `params.portvec`, initializes each `port_info`, and installs the returned MAC address on the netdev.
- `t4_init_port_mirror()`, lines 9717-9731: allocates a mirror VI and optionally returns its VIID.
- CIM debug/data access APIs, lines 9743-9979: read CIM queue configuration, inbound/outbound queue contents, direct CIM internal memory, and CIM logic analyzer contents, with wait loops around hardware busy bits and restoration of LA running state.
- `t4_tp_read_la()`, lines 9991-10026: freezes TP LA if needed, reads `TPLA_SIZE` 64-bit entries in ring order, marks the last incomplete entry invalid, and restores the original running state.
- `t4_idma_monitor_init()` and `t4_idma_monitor()`, lines 10045-10153: initialize and maintain synthesized stall timers for two SGE ingress DMA engines, emitting repeated warnings and decoded state if hardware same-state counters remain over a one-second threshold.
- `t4_load_cfg()`, lines 10163-10212: erases and optionally writes the firmware configuration file region in serial flash.
- `t4_set_vf_mac_acl()`, lines 10222-10254: sends `FW_ACL_MAC_CMD` to set one selected MAC ACL slot group for a VF, without enabling the ACL.
- `t4_read_pace_tbl()` and `t4_get_tx_sched()`, lines 10263-10311: read TP pace table and traffic scheduler rate/IPG state through TP direct or TM PIO access.
- `t4_sge_ctxt_rd()` and `t4_sge_ctxt_rd_bd()`, lines 10322-10373: read SGE contexts through firmware LDST or, for debugging when firmware is unavailable, directly through `SGE_CTXT_CMD_A`.
- `t4_sched_params()`, lines 10375-10404: writes scheduler class parameters through `FW_SCHED_CMD`.
- `t4_i2c_rd()`, lines 10418-10461: reads I2C data through firmware LDST, enforcing max one `I2C_PAGE_SIZE` and rejecting reads crossing the first page boundary.
- `t4_set_vlan_acl()`, lines 10470-10495: writes a VF VLAN ACL command, enabling drop/no-vlan behavior when a nonzero VLAN is supplied.
- `modify_device_id()`, lines 10504-10564: private helper that walks chained option ROM images, updates legacy/HP image device IDs, and recalculates legacy checksum.
- `t4_load_boot()`, lines 10577-10683: validates and writes option ROM boot image data to flash, prevents encroachment on firmware sectors, adapts device IDs to PF0, writes all pages after the first before committing the first page.
- `t4_flash_bootcfg_addr()` and `t4_load_bootcfg()`, lines 10694-10774: locate, validate, erase, write, and 4-byte-pad OptionROM boot configuration data in flash.

## Control Flow

Initialization is staged. `t4_prep_adapter()` must run early because later code relies on `params.chip`, `params.arch`, `params.sf_size`, `params.sf_nsec`, and default port/core-clock values. `t4_init_sge_params()` fills the SGE parameters consumed by `t4_bar2_sge_qregs()`. `t4_init_tp_params()` fills TP filter shifts and timer information consumed by filtering, scheduler, pace, and debug logic. `t4_init_portinfo()` is lower level than `t4_port_init()` and performs firmware port capability negotiation before VI allocation and link config setup.

Firmware command flows use zeroed command structs, big-endian field packing, `FW_CMD_REQUEST_F` plus read/write/exec flags, and `t4_wr_mbox()` or `t4_wr_mbox_meat()`. Register/debug flows write selector/config registers, wait for busy bits to clear with `t4_wait_op_done()`, then read data registers. Flash update flows validate size/signature/address constraints, erase sectors, and then write page-sized chunks; boot image writes defer page zero until the rest succeeds.

## State Mutated or Cached

- `adapter->params`: flash size/sector count, chip code, architecture constants, CIM LA size, PCI params, debug defaults, device-log memory tuple, SGE page/QPP fields, TP timer/filter/hash/encap fields, and firmware port capability support.
- `struct port_info`: `viid`, `tx_chan`, `lport`, `rss_size`, `rx_cchan`, `vivld`, `vin`, `port_type`, `mdio_addr`, `mod_type`, `rss_mode`, and `link_cfg`.
- Netdev state: `t4_port_init()` updates each port netdev hardware address with `eth_hw_addr_set()`.
- Hardware state: shutdown clears interrupt/GPIO/SIGNAL_DET/SGE enable; CIM and TP LA readers temporarily freeze and restore logic analyzers; flash loaders erase and program persistent serial flash; ACL/scheduler/I2C helpers delegate state changes to firmware.
- `struct sge_idma_monitor_state`: stores one-second core-clock threshold, per-IDMA stall timers, warning countdowns, last decoded states, and queue IDs.

## Dependencies

This chunk depends heavily on earlier helpers in `t4_hw.c`: register accessors, `t4_wait_op_done()`, mailbox helpers, `t4_query_params()`, `t4_set_params()`, `t4_alloc_vi()`, `init_link_config()`, capability conversion helpers, `t4_tp_pio_read()`, `t4_tp_tm_pio_read()`, `t4_flash_cfg_addr()`, `t4_flash_erase_sectors()`, `t4_write_flash()`, `core_ticks_per_usec()`, `dack_ticks_to_usec()`, `t4_get_tp_e2c_map()`, and `t4_sge_decode_idma_state()`.

Header dependencies include `cxgb4.h` for adapter/port/parameter structures, BAR2 queue type, boot image structures, flash constants, and prototypes; `t4_hw.h` for CIM/TP LA sizes, SGE context type, and flash page/sector sizes; `t4_regs.h` for register addresses and bitfield macros; and `t4fw_api.h` for firmware command layouts and capability/parameter macros.

Observed external call sites include probe/bring-up in `cxgb4_main.c` (`t4_prep_adapter()`, `t4_init_sge_params()`, `t4_init_tp_params()`, `t4_init_devlog_params()`, `t4_port_init()`), panic/error shutdown in `cxgb4_main.c`, SGE queue BAR2 setup in `cxgb4_main.c` and `sge.c`, IDMA periodic monitoring in `sge.c`, debug/CUDBG CIM queue reporting in `cxgb4_debugfs.c` and `cudbg_lib.c`, and ethtool flash update paths in `cxgb4_ethtool.c`.

## Risks and Edge Cases

- `t4_load_bootcfg()` dereferences `cfg_data` to check the bootcfg signature before the `size == 0` erase-only path, so a caller passing `NULL, 0` would fault. Unlike `t4_load_cfg()`, erase-only semantics are documented in comments but not safe before the header access.
- `t4_load_boot()` also has comments for a `size == 0` erase-only path, but its earlier size check rejects sizes below `BOOT_MIN_SIZE`; the erase-only branch after sector erase appears unreachable for zero size.
- `t4_set_vf_mac_acl()` switches only on `start` values 0-3 and has no default error path. Invalid `start` values send a command with `nmac` set but no copied address slot.
- `t4_set_vf_mac_acl()` copies the full destination slot array size from `addr` regardless of `naddr`, so caller-provided buffer length and `start`/`naddr` consistency are assumed outside this chunk.
- `modify_device_id()` walks chained ROM images using image-provided `size512`, `pcir_offset`, and final-image indicator without local bounds checking against `size`; it relies on previous primitive validation and caller-provided image integrity.
- `t4_load_boot()` writes boot image body in fixed `SF_PAGE_SIZE` chunks after `size -= SF_PAGE_SIZE`; if the validated boot image size is not a multiple of `SF_PAGE_SIZE`, the unsigned loop can underflow on the final partial page. Cross-check whether ethtool validation guarantees 512-byte increments and therefore 256-byte alignment.
- `t4_i2c_rd()` prevents reads larger than one I2C page and prevents crossing from offsets below `I2C_PAGE_SIZE` to above it, but does not reject offsets already beyond the first page. This may be intentional for page-addressed devices, but the page-boundary semantics are not fully visible here.
- Several debug paths can return partial data or leave caller buffers partly initialized on timeout/error (`t4_read_cim_ibq()`, `t4_read_cim_obq()`, `t4_cim_read_la()`).
- Hardware waits use bounded polling; firmware unavailability and stuck busy bits propagate errors in most paths, while some direct register helpers are `void` and cannot report failures.
- `t4_idma_monitor()` subtracts `ticks` from `idma_warn[i]`; if signed countdown becomes negative, the next warning is emitted and the value is reset, which is intentional but depends on callers passing sane positive `hz` and `ticks`.

## Unresolved Cross-Chunk References

- The complete `t4_get_flash_params()` body starts before this chunk; vendor handling for earlier cases and the source of the `found:` path are outside this range.
- Firmware mailbox behavior, timeout policy, and command serialization are defined earlier in `t4_wr_mbox*()` helpers.
- Flash write/erase correctness, serial flash locking, and erase sector calculations depend on earlier `t4_write_flash()` and `t4_flash_erase_sectors()` implementations.
- Exact meanings and valid ranges for many hardware bitfields are in generated/register headers, not in this chunk.
- Caller-side validation for ethtool boot/bootcfg updates is partly in `cxgb4_ethtool.c`; whether it prevents the `t4_load_boot()` partial-page and ROM-chain bounds risks needs cross-file confirmation.
- The call ordering contract among `t4_prep_adapter()`, firmware initialization, `t4_init_sge_params()`, `t4_init_tp_params()`, and port initialization is enforced by `cxgb4_main.c`, outside this chunk.
