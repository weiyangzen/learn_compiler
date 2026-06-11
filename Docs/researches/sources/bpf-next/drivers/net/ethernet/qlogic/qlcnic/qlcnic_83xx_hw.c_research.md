# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_hw.c

Source group: `group-002625-9b5456e0e8a1`
Grouped report: `Docs/researches/groups/group-002625-9b5456e0e8a1_research.md`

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
