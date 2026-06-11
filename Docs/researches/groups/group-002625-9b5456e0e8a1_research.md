## `sources/bpf-next/drivers/net/ethernet/qlogic/qla3xxx.h`

- Purpose: core hardware contract for the older `qla3xxx` NIC driver. It defines the on-card IOCB formats, MMIO register pages, EEPROM/NVRAM layout, RX/TX queue element formats, and the top-level `struct ql3_adapter`.
- Important symbols:
  - IOCB opcodes and packed request/response structs: `ob_mac_iocb_req`, `ob_ip_iocb_req`, `ib_mac_iocb_rsp`, `ib_ip_iocb_rsp`, plus flag bits for checksum/offload/continuation behavior.
  - Register maps: `struct ql3xxx_common_registers`, `struct ql3xxx_port_registers`, `struct ql3xxx_host_memory_registers`, `struct ql3xxx_local_ram_registers`.
  - Persistent config: `struct eeprom_data` and nested `eeprom_port_cfg`, `eeprom_function_cfg`, `eeprom_bios_cfg`.
  - Runtime queues/buffers: `lrg_buf_q_entry`, `ql_rcv_buf_cb`, `oal`, `ql_tx_buf_cb`.
  - Driver state anchor: `struct ql3_adapter` with PCI/netdev pointers, NAPI, work items, DMA queue state, NVRAM cache, and link/PHY metadata.
- Dependencies visible in the header: Linux DMA mapping helpers (`DEFINE_DMA_UNMAP_*`), networking objects (`sk_buff`, `net_device`, `napi_struct`), PCI, timers, spinlocks, and MMIO annotations. Those must be supplied by the `.c` file include chain.
- Integration role: this file is effectively the device ABI for the driver. The C implementation will build descriptors exactly from these layouts, program the register pages using these offsets, and interpret EEPROM contents using these packed structs.
- Risks:
  - `#pragma pack(1)` and many `__le*` fields mean structure size/alignment must stay exact; casual edits can break firmware/hardware communication.
  - `struct eeprom_bios_cfg` uses C bitfields, which are layout-sensitive and easy to mishandle across compilers/endianness assumptions.
  - Queue/address macros like `LS_64BITS` / `MS_64BITS` and buffer flag overloading rely on exact bit slicing.
  - The file mixes 3022/3032-specific opcodes and port-control bits; callers must select by device/revision correctly.
- Study notes: read this in layers: IOCB wire format first, then page-0/page-1/page-2 register maps, then EEPROM layout, then the runtime `ql3_adapter` object that ties those pieces together.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/Makefile`

- Purpose: Kbuild composition for the `qlcnic` driver.
- Important configuration:
  - Base module: `obj-$(CONFIG_QLCNIC) := qlcnic.o`
  - Always-built object list for the driver includes generic pieces plus 83xx support: `qlcnic_hw.o`, `qlcnic_main.o`, `qlcnic_init.o`, `qlcnic_ethtool.o`, `qlcnic_ctx.o`, `qlcnic_io.o`, `qlcnic_sysfs.o`, `qlcnic_minidump.o`, `qlcnic_83xx_hw.o`, `qlcnic_83xx_init.o`, `qlcnic_83xx_vnic.o`, `qlcnic_sriov_common.o`.
  - Optional feature objects:
    - `CONFIG_QLCNIC_SRIOV` adds `qlcnic_sriov_pf.o`
    - `CONFIG_QLCNIC_DCB` adds `qlcnic_dcb.o`
- Dependencies: Kconfig symbols control whether the module exists at all and whether SR-IOV/DCB support is compiled in.
- Integration role: this file shows that 83xx code is part of the main `qlcnic` build, not a separate module, and that some runtime paths in the headers/C files only exist when SR-IOV or DCB is enabled at build time.
- Risks:
  - Research on behavior must account for conditional compilation: PF SR-IOV code and DCB code may be absent from a given build.
  - Object inclusion order is fixed here; symbol availability assumptions should match that composition.
- Study notes: this is the quickest map of the subsystem split: generic driver core, 83xx-specific code, virtualization support, sysfs, and dump support.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic.h`

- Purpose: primary shared header for `qlcnic`. It centralizes driver versioning, firmware/flash metadata, descriptor formats, adapter/runtime state, mailbox command shapes, feature/state flags, device IDs, and the hardware/nic operation vtables.
- Important symbols/configuration:
  - Versioning and firmware thresholds: `QLCNIC_DRIVER_VERSION`, `QLCNIC_DECODE_VERSION`, `QLCNIC_MIN_FW_VERSION`.
  - DMA descriptor ABI: `cmd_desc_type0`, `rcv_desc`, `status_desc`.
  - Flash/ROM structures: `qlcnic_flt_header`, `qlcnic_flt_entry`, `qlcnic_fdt`.
  - Core runtime objects:
    - `struct qlcnic_adapter`: driver-facing instance state.
    - `struct qlcnic_hardware_context`: hardware/firmware capability state and ops dispatch.
    - ring/context structs: `qlcnic_host_rds_ring`, `qlcnic_host_sds_ring`, `qlcnic_host_tx_ring`, `qlcnic_recv_context`.
  - Firmware protocol structs: `qlcnic_hostrq_*`, `qlcnic_cardrsp_*`, `qlcnic_fw_msg`, `qlcnic_nic_req`, `qlcnic_cmd_args`.
  - Dispatch tables:
    - `struct qlcnic_hardware_ops` for chip-family-specific implementation.
    - `struct qlcnic_nic_template` for higher-level family/personality behavior.
    - `struct qlcnic_mbx_ops` for mailbox queueing/encoding/decoding.
  - Inline helpers wrap those ops tables, so most callers stay generic.
- Dependencies visible here:
  - Linux core/net headers, plus local headers `qlcnic_hdr.h`, `qlcnic_hw.h`, `qlcnic_83xx_hw.h`, `qlcnic_dcb.h`.
  - Many function declarations point into `qlcnic_main.c`, `qlcnic_init.c`, `qlcnic_ethtool.c`, 83xx files, and SR-IOV/DCB code.
- Integration role: this is the subsystem contract between generic code and chip-specific code. The 83xx implementation in `qlcnic_83xx_hw.c` plugs into the `hw_ops` and `nic_ops` function-pointer tables declared here.
- Risks:
  - Heavy use of `__packed`, mixed-size bit encodings, and explicit endian types makes mailbox/context structs ABI-sensitive.
  - State is split across `adapter->state` bitflags, `adapter->flags`, and hardware-context fields, which is concurrency-sensitive.
  - Some no-wait mailbox users allocate command objects dynamically; lifetime depends on mailbox worker completion.
  - Inline wrappers assume `ahw->hw_ops` / `adapter->nic_ops` are initialized before use.
- Study notes: the best reading path is `qlcnic_adapter` -> `qlcnic_hardware_context` -> ops tables -> mailbox structs -> ring/context structs. That shows both the software architecture and the firmware boundary.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_hw.c`

- Purpose: 83xx-family implementation of the `qlcnic` hardware interface. It supplies the `hw_ops` and `nic_ops` bodies for register access, interrupt setup, mailbox transport, context creation/destruction, link/LED/RSS/LRO control, diagnostics, flash access, AEN handling, and PCI AER recovery.
- Important symbols/configuration:
  - Static dispatch tables:
    - `qlcnic_83xx_hw_ops`
    - `qlcnic_83xx_ops`
  - Mailbox command metadata: `qlcnic_83xx_mbx_tbl` drives per-op argument sizing.
  - Register tables: `qlcnic_83xx_reg_tbl`, `qlcnic_83xx_ext_reg_tbl`, consumed via enum indices from the companion header.
  - Core flows:
    - Register indirection: `__qlcnic_set_win_base`, `qlcnic_83xx_rd_reg_indirect`, `qlcnic_83xx_wrt_reg_indirect`
    - Interrupt setup and handlers: `qlcnic_83xx_setup_intr`, `qlcnic_83xx_setup_mbx_intr`, `qlcnic_83xx_intr`, `qlcnic_83xx_handle_aen`
    - Mailbox engine: `qlcnic_83xx_issue_cmd`, `qlcnic_83xx_alloc_mbx_args`, `qlcnic_83xx_mailbox_worker`, encode/decode/enqueue/dequeue helpers
    - Context lifecycle: `qlcnic_83xx_create_rx_ctx`, `qlcnic_83xx_create_tx_ctx`, `qlcnic_83xx_del_rx_ctx`, `qlcnic_83xx_del_tx_ctx`
    - Config paths: promisc/IP/MAC/RSS/LRO/coalescing/link/pause/LED
    - Diagnostics: interrupt and loopback tests, temp interrupt path, diag resource reattach
    - Flash/firmware tooling: lock/read/write/erase helpers, FDT read, manufacturer ID, register dump helpers
- Dependencies visible in this file:
  - `qlcnic.h` and `qlcnic_sriov.h`
  - Extensive reliance on macros/types from `qlcnic_83xx_hw.h` through the include chain
  - Generic helpers declared in `qlcnic.h`, such as `qlcnic_enable_msix`, `qlcnic_attach`, `qlcnic_fw_create_ctx`, `qlcnic_do_lb_test`, `qlcnic_advert_link_change`
- Integration role:
  - `qlcnic_83xx_register_map()` attaches this implementation to a `qlcnic_hardware_context`.
  - Generic code in other `qlcnic` files can then call inline wrappers from `qlcnic.h` and land in this chip-specific logic.
  - The mailbox worker is the key bridge between generic control operations and 83xx firmware.
- Risks:
  - Mailbox timeouts are high-impact: worker marks mailbox not ready, dumps registers/mailbox contents, and requests reset with `QLCNIC_FORCE_FW_DUMP_KEY`.
  - Legacy INTx fallback is explicitly unsupported for PCI function `>= 8`.
  - Many control operations use `QLC_83XX_MBX_CMD_NO_WAIT`; ownership of the allocated command is handed to mailbox completion logic.
  - Flash operations depend on strict locking, poll loops, and exact magic command sequences.
  - Loopback and IDC flows hinge on async AEN delivery and shared status bits; reset races are handled but still delicate.
- Study notes:
  - Start from `qlcnic_83xx_hw_ops` to see the full feature surface.
  - Then trace mailbox lifecycle: alloc args -> enqueue -> worker encode -> FW signal -> AEN/response -> decode.
  - After that, read RX/TX context creation, because many runtime features depend on context IDs and interrupt-table wiring.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_hw.h`

- Purpose: 83xx-specific hardware definition header. It supplies register offsets, mailbox/flash/IDC constants, packed request/response structs, helper macros for decoding link/AEN/firmware state, and function prototypes implemented in `qlcnic_83xx_hw.c` and related 83xx files.
- Important symbols/configuration:
  - BAR/register layout: `QLC_83XX_CRB_WIN_*`, semaphore registers, INTx registers, flash register addresses.
  - Mailbox protocol structs: `qlcnic_sds_mbx`, `qlcnic_rds_mbx`, `qlcnic_rcv_mbx_out`, `qlcnic_tx_mbx`, `qlcnic_tx_mbx_out`, `qlcnic_intrpt_config`, `qlcnic_macvlan_mbx`.
  - IDC/runtime support: `struct qlc_83xx_idc`, `enum qlcnic_83xx_states`, mailbox response state enums.
  - Link/pause/LED decoding macros: `QLC_83XX_CURRENT_LINK_SPEED`, `QLC_83XX_SFP_MODULE_TYPE`, `QLC_83XX_AUTONEG`, `QLC_83XX_CFG_STD_*`, `QLC_83XX_LED_CONFIG`.
  - Flash control constants: erase/write/read signatures, polling thresholds, lock timeout, sector size.
  - Function prototype surface is broad: mailbox, intr, flash, link settings, stats, AER, IDC, minidump, vNIC, memory writes.
- Dependencies: includes `qlcnic_hw.h` and Linux basic types/ethernet helpers; many constants rely on generic macros like `BIT_*`, `LSW/MSW/LSB/MSB`, and shared `qlcnic` structs.
- Integration role: this is the ABI companion to `qlcnic_83xx_hw.c`. The enum `qlc_83xx_ext_regs` must stay in sync with `qlcnic_83xx_ext_reg_tbl[]`, and the packed mailbox structs must match the sizes assumed in `qlcnic_83xx_mbx_tbl`.
- Risks:
  - Endian-conditional struct layouts are critical; mailbox fields are manually packed into `u32` arrays in the C file.
  - Many macros encode magic hardware values and signatures; incorrect edits would silently break firmware interaction.
  - Similar names across generic and 83xx-specific layers can be easy to confuse (`QLCNIC_*` vs `QLC_83XX_*`).
- Study notes: use this as the reference map while reading `qlcnic_83xx_hw.c`; especially correlate enum register indices with the `.c` register tables and match mailbox struct layouts to the command-encoding code.
