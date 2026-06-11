## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_hw.c`

**Purpose:** This chunk contains low-level Chelsio T4/T5/T6 adapter hardware support routines: adapter preparation/shutdown, BAR2 queue register mapping, firmware/device-log/SGE/TP parameter discovery, port/VI initialization, CIM/TP debug access, IDMA hang monitoring, flash configuration/boot image loading, VF ACL programming, scheduler queries, SGE context reads, and I2C reads.

**Important symbols/configuration:**
- `t4_prep_adapter()` detects PCI/chip generation, flash size, core architecture limits, default port/VPD state, and PCIe completion timeout.
- `t4_shutdown_adapter()` disables interrupts, drops link signaling, and disables global SGE operation.
- `t4_bar2_sge_qregs()` maps absolute SGE queue IDs into BAR2 offsets and queue IDs, including inferred queue-ID handling.
- `t4_init_devlog_params()`, `t4_init_sge_params()`, `t4_init_tp_params()` populate cached adapter parameter structures from registers or firmware.
- `t4_filter_field_shift()` derives compressed filter tuple offsets from `TP_VLAN_PRI_MAP`.
- `t4_init_portinfo()`, `t4_port_init()`, `t4_init_port_mirror()` allocate VIs and initialize per-port state.
- `t4_read_cim*()`, `t4_cim_read/write()`, `t4_cim_read_la()`, `t4_tp_read_la()` expose CIM/TP debug and logic-analyzer data paths.
- `t4_idma_monitor_init()` and `t4_idma_monitor()` track potentially stuck SGE ingress DMA engines.
- `t4_load_cfg()`, `t4_load_boot()`, `t4_load_bootcfg()` erase/write flash-resident configuration, boot ROM, and boot configuration data.
- `t4_set_vf_mac_acl()` and `t4_set_vlan_acl()` program VF MAC/VLAN ACL firmware commands.
- `t4_sge_ctxt_rd()` uses firmware; `t4_sge_ctxt_rd_bd()` bypasses firmware for debug context reads.
- Constants such as `SGE_IDMA_WARN_THRESH`, `SGE_IDMA_WARN_REPEAT`, `FLASH_CFG_MAX_SIZE`, `FLASH_BOOTCFG_MAX_SIZE`, `BOOT_MIN_SIZE`, `BOOT_MAX_SIZE`, `SF_PAGE_SIZE`, and chip-generation macros gate behavior.

**Dependencies:** The code depends heavily on kernel PCI/device helpers, endian helpers, mailbox firmware commands, Chelsio register accessors (`t4_read_reg`, `t4_write_reg`, `t4_wait_op_done`, etc.), hardware bitfield macros, adapter/port structures, flash helpers, and firmware command structs such as `fw_devlog_cmd`, `fw_port_cmd`, `fw_ldst_cmd`, `fw_sched_cmd`, and ACL command types.

**Integration role:** These routines sit below normal network-port operation. They initialize hardware-derived capability state used by the driver, negotiate firmware feature formats, allocate VIs, configure per-port link metadata, provide debug dump primitives, and write persistent flash assets. Higher-level driver paths can rely on cached `adapter->params`, `port_info`, RSS mode, scheduler state, and diagnostic access routines established here.

**Risks and edge cases:**
- Flash writes are high impact; size checks, sector calculations, signature validation, and delayed first-page boot writes are important safeguards.
- `t4_load_boot()` assumes page-sized write loops after subtracting `SF_PAGE_SIZE`; malformed or very small sizes are guarded by `BOOT_MIN_SIZE`.
- BAR2 queue offset logic depends on correct `hps`, `eq_qpp`, and `iq_qpp` initialization.
- Older firmware fallback in `t4_init_tp_params()` intentionally weakens filter-mask validation by mirroring filter mode.
- Debug register access can return `-EBUSY`, timeout, or partial reads; caller handling matters.
- `modify_device_id()` walks chained ROM images based on embedded header sizes, so corrupted images could make this risky despite earlier primitive validation.
- `t4_set_vf_mac_acl()` selects a start slot with no default error path for unexpected `start` values visible in this chunk.

**Study notes:** Read this as hardware-contract code: most logic is translating adapter generation, firmware ABI, and register layout into driver-owned cached state. The repeated pattern is: validate hardware/firmware input, convert endian/bitfields, cache in `adapter->params` or `port_info`, and keep fallback paths for older firmware or broken firmware access. Flash and debug paths deserve extra care because they either mutate persistent adapter state or operate when firmware/hardware may already be unhealthy.
