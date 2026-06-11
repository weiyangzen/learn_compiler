## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_hw.c`

Partial view of the Chelsio T4/T5/T6 hardware support layer. This chunk implements low-level register access helpers, firmware mailbox protocol, flash/EEPROM/VPD handling, firmware versioning/upgrades, link configuration, interrupt dispatch, RSS/TP/MPS statistics, and many firmware command wrappers used by the cxgb4 Ethernet driver.

Purpose:
- Provides the hardware/firmware control path for Chelsio adapters.
- Bridges Linux driver state (`struct adapter`, `struct port_info`, `struct link_config`) to chip registers and firmware mailbox commands.
- Handles chip-family differences for T4, T5, and T6 via `is_t4()`, `is_t5()`, `is_t6()`, and `CHELSIO_CHIP_VERSION()`.

Important symbols and configuration:
- Register helpers: `t4_wait_op_done_val`, `t4_set_reg_field`, `t4_read_indirect`, `t4_write_indirect`.
- Mailbox path: `t4_wr_mbox_meat_timeout`, `t4_wr_mbox_meat`, `get_mbox_rpl`, `fw_asrt`, `t4_record_mbox`.
- PCI/VPD/EEPROM: `t4_hw_pci_read_cfg4`, `t4_read_pcie_cfg4`, `t4_eeprom_ptov`, `t4_seeprom_wp`, `t4_get_raw_vpd_params`, `t4_get_vpd_params`.
- Memory-window access: `t4_memory_rw_init`, `t4_memory_update_win`, `t4_memory_rw_residual`, `t4_memory_rw`.
- Firmware/flash: `sf1_read`, `sf1_write`, `flash_wait_op`, `t4_read_flash`, `t4_write_flash`, `t4_load_fw`, `t4_fw_upgrade`, `t4_prep_fw`, `t4_fw_halt`, `t4_fw_restart`.
- Versioning: `t4_get_fw_version`, `t4_get_bs_version`, `t4_get_tp_version`, `t4_get_exprom_version`, `t4_get_version_info`, `t4_dump_version_info`, `t4_check_fw_version`.
- Link capabilities: `fwcaps16_to_caps32`, `fwcaps32_to_caps16`, pause/FEC converters, `t4_link_acaps`, `t4_link_l1cfg_core`, `t4_restart_aneg`, `t4_handle_get_port_info`.
- Interrupt infrastructure: `struct intr_info`, `t4_handle_intr_status`, `t4_slow_intr_handler`, and module handlers for PCIe, TP, SGE, CIM, ULP, PM, CPLSW, LE, MPS, memory, MA, SMB, NCSI, XGMAC, PL.
- RSS/TP helpers: `t4_config_rss_range`, `t4_config_glbl_rss`, `t4_config_vi_rss`, `t4_read_rss`, TP indirect read/write wrappers, RSS key/config readers, TP MIB/stat readers.
- VI/MAC/filter/queue FW wrappers: `t4_alloc_vi`, `t4_free_vi`, `t4_set_rxmode`, MAC filter allocation/free/change helpers, VI enable/identify helpers, IQ/EQ free helpers.
- Large static register dump maps: `t4_reg_ranges`, `t5_reg_ranges`, `t6_reg_ranges` used by `t4_get_regs`.

Dependencies:
- Linux kernel APIs: PCI/VPD access, endian helpers, `msleep`/`mdelay`/`udelay`, spinlocks, linked lists, device logging, `vmalloc`.
- Local headers define chip registers, bitfields, firmware ABI structs, constants, and adapter structures: `cxgb4.h`, `t4_regs.h`, `t4_values.h`, `t4fw_api.h`, `t4fw_version.h`.
- Firmware command ABI is central: most operations construct `fw_*_cmd` structs with big-endian fields and submit them through `t4_wr_mbox*`.

Integration role:
- This file is the driver’s main control-plane hardware backend. Higher-level cxgb4 code can request link changes, RSS setup, VI allocation, MAC filter changes, stats reads, firmware upgrades, and error handling without directly manipulating most registers.
- It also mediates compatibility across firmware capability formats (`FW_CAPS16` vs 32-bit caps) and chip generations.
- The mailbox queueing logic serializes firmware command access through `adap->mbox_lock` and `adap->mlist`.

Risks and sharp edges:
- Hardware access is timing-sensitive. Many functions rely on polling loops, fixed retry counts, and explicit readbacks to flush posted writes.
- Endianness is subtle. Flash, mailbox, firmware structs, memory-window reads, and host buffers use a mix of CPU, little-endian, and big-endian representations.
- `t4_memory_rw_residual()` writes residual bytes by assigning `last.word = *buf`, where `buf` is `u8 *`; this visible code deserves scrutiny because it appears to promote only one byte into a word before clearing trailing bytes.
- `t4_config_rss_range()` packs entries in groups of three while decrementing `nq` by 3 even when the final command count is not a multiple of three; correctness depends on firmware command layout and caller expectations.
- `t4_sge_decode_idma_state()` first selects T4/T5/T6 decode tables, then immediately overrides T6 to use the T5 table in the later `if (is_t4) ... else ...` block. That visible redundancy may be intentional history or a bug.
- Several paths call `t4_fatal_err()` after fatal interrupts or mailbox timeouts, so false positives in status handling can take the adapter down.
- Firmware upgrade flow intentionally invalidates the first firmware page version until the final write succeeds; interrupted updates can leave firmware unusable.
- `t4_handle_fw_rpl()` assumes it finds a matching `port_info`; in this chunk, no null check is visible before passing `pi` to `t4_handle_get_port_info()`.

Study notes:
- Read this file with the firmware ABI header open; most command construction is dense bitfield packing.
- Track three major access methods separately: direct MMIO registers, indirect address/data register pairs, and firmware LDST mailbox commands.
- For link behavior, compare `init_link_config()`, `t4_link_acaps()`, and `t4_handle_get_port_info()` together because comments explicitly say their logic is parallel.
- For interrupt behavior, start at `t4_slow_intr_handler()` and follow each module-specific handler.
- For firmware lifecycle, the key sequence is `t4_fw_hello()` → firmware prep/version checks → optional `t4_fw_upgrade()` → `t4_fw_initialize()`/link and resource setup.
- This chunk ends inside `t4_get_flash_params()` while decoding flash manufacturer IDs, so flash geometry handling is incomplete in the provided view.
