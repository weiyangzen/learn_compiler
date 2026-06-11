# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic.h

Source group: `group-002625-9b5456e0e8a1`
Grouped report: `Docs/researches/groups/group-002625-9b5456e0e8a1_research.md`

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
