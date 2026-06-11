## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_hw.h`
- Purpose: common hardware-facing constants for the Chelsio T4/T5/T6 family: queue/table sizes, EEPROM/flash layout, mailbox ownership, SGE queue semantics, PCIe memory windows, and small descriptor structs.
- Important symbols/configuration: `NCHAN`, `RSS_NENTRIES`/`T6_RSS_NENTRIES`, `MBOX_LEN`, `TRACE_LEN`, `enum ctxt_type`, `enum pcie_memwin`, `struct sge_qstat`, `struct rsp_ctrl`, response parsing macros (`RSPD_*`), interrupt deferral macros (`QINTR_*`), flash section map (`FLASH_*`), SGE timestamp extraction, and SFP/I2C constants (`I2C_DEV_ADDR_*`, `SFP_DIAG_*`).
- Dependencies: only includes `<linux/types.h>`, but uses kernel-style endian types and `BIT(...)` near the end, so practical use assumes broader kernel header context.
- Integration role: this is the low-level shared contract for queue sizing, flash/NVM partitioning, response descriptor decoding, and transceiver EEPROM access; other cxgb4 code will pair these values with MMIO/register access and CPL message layouts.
- Risks: many constants are ASIC-generation specific (`T6_*` alongside generic values); using the wrong one can mis-size RSS tables or PM stats. The flash partition map is hard-coded and assumes a standard layout. Bitfield helper macros are untyped and easy to misuse.
- Study notes: read this together with `t4_regs.h` and `t4_msg.h`; `t4_hw.h` gives “what exists” and “how big it is,” while the others define how to drive it.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_msg.h`
- Purpose: wire-format header for Chelsio CPL/ULP work requests and replies. It defines opcodes, error/status enums, protocol mode flags, and the packed structs/macros used to talk to firmware/ASIC offload engines.
- Important symbols/configuration: `CPL_*` opcode enum, `enum CPL_error`, `ULP_MODE_*`, `union opcode_tid`, `MK_OPCODE_TID`, `GET_TID`, `struct rss_header`, `struct work_request_hdr`, connection open/accept/establish structs, `cpl_tx_pkt*`, `cpl_tx_data`, ULP scatter/gather structs, TLS/security message structs (`cpl_tx_sec_pdu`, `cpl_tx_tls_sfo`, `cpl_tls_data`, `cpl_rx_tls_cmp`), and many field encoders/decoders.
- Dependencies: `<linux/types.h>`, kernel endian conversion/macros (`__be*`, `be32_to_cpu`), and `__LITTLE_ENDIAN_BITFIELD`-controlled bitfield layout.
- Integration role: central ABI between driver and hardware/firmware for TCP offload, RDMA, iSCSI, TLS, tunneling, RX/TX packet steering, and queue update events. Any code constructing WRs or parsing CPLs depends on this file being exact.
- Risks: extremely layout-sensitive. T4/T5/T6 variants coexist (`cpl_t5_*`, `cpl_t6_*`) and differ in field placement. Bitfields are endianness-dependent. There are visible maintenance hazards: duplicate macro names/redefinitions (`RXF_SYN_*`, `ULPTX_CMD_*`, `ULPTX_NSGE_*`, `ULP_TX_SC_MORE_*`) and one likely typo/bug, `ULP_TXPKT_DATAMODIFY__M`, which is referenced but not defined.
- Study notes: the recurring pattern is “packed struct + `*_S/M/V/G` macros.” `WR_HDR` injects the common work-request prefix; `opcode_tid` is the core discriminator for most CPLs.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_pci_id_tbl.h`
- Purpose: macro-generated PCI device ID table source shared across drivers/functions, so the product list is maintained once and instantiated with different PCI function encodings.
- Important symbols/configuration: required metaprogramming hooks `CH_PCI_DEVICE_ID_FUNCTION`, `CH_PCI_ID_TABLE_ENTRY`, `CH_PCI_DEVICE_ID_TABLE_DEFINE_END`, optional `CH_PCI_DEVICE_ID_FUNCTION2`, helper `CH_PCI_ID_TABLE_FENTRY`, and the full T4/T5/T6 device-ID list.
- Dependencies: this header is intentionally not standalone; callers must predefine the table-construction macros before inclusion.
- Integration role: lets PF/VF-specific driver code derive a correct `pci_device_id` table from one shared SKU catalog. The `0xVFPP` encoding scheme is documented here and drives the `| ((FUNCTION) << 8)` transformation.
- Risks: inclusion-order sensitive and compile-time fragile if required macros are missing. Because function bits are synthesized, an incorrect `CH_PCI_DEVICE_ID_FUNCTION` silently yields the wrong match table. Product comments are uneven, especially for T6.
- Study notes: this is pure preprocessor data plumbing, not runtime logic. Read it as a template that expands into one or two table entries per SKU.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_regs.h`
- Purpose: master MMIO register map and bitfield definitions for cxgb4 hardware blocks: SGE, PCIe, memory controllers, CIM, TP, MPS, ULP, SF, PL, LE, port MAC/XGMAC, and related debug/stat units.
- Important symbols/configuration: base/stride helpers (`PF_REG`, `PORT_REG`, `MC_REG`, `EDC_REG`, `T5_PORT_REG`), module register addresses (`SGE_*_A`, `PCIE_*_A`, `TP_*_A`, `MPS_*_A`, etc.), and a very large set of `*_S`, `*_M`, `*_V`, `*_G`, `*_F` macros for encoding/decoding fields.
- Dependencies: none directly included; this is a pure preprocessor register description layer meant to be consumed by driver MMIO helpers elsewhere.
- Integration role: foundational hardware ABI for all register programming, interrupt handling, debug capture, statistics collection, mailbox access, RSS configuration, memory sizing, filter programming, and tracing.
- Risks: the file is dense and easy to misuse. T4/T5/T6 variants are interleaved, so choosing the wrong field width/shift is a real hazard. There are visible duplicate/repeated definitions (`SGE_DOORBELL_CONTROL_A`, `SGE_CTXT_CMD_A`, `ENABLE_DROP_*`, `HP_INT_THRESH_*`, `DATALKPTYPE_*`, `NUM_MPS_CLS_SRAM_L_INSTANCES`), which increases ambiguity during maintenance.
- Study notes: organize it mentally by hardware block, not by file order. The recurring convention is address macro `*_A`, shift/mask/value/get macros for each field, and base+stride helpers for replicated register banks.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_tcb.h`
- Purpose: field map for hardware TCP Control Blocks, used when reading/updating per-connection state in offloaded connections.
- Important symbols/configuration: word/shift/mask/value macros for L2T index, SMAC select, flags, RSS info, TCP state, timestamps, sequence numbers, receive window, request queue start, and selected flag bits such as `TF_DROP_S`, `TF_DIRECT_STEER_S`, `TF_CORE_BYPASS_F`, `TF_NON_OFFLOAD_F`.
- Dependencies: no includes, but it uses `__u64`, so it is not self-contained and assumes prior kernel type definitions.
- Integration role: complements CPL operations like `CPL_GET_TCB` and `CPL_SET_TCB_FIELD`; higher-level offload/TLS/iSCSI code can target exact TCB words and bits using these definitions.
- Risks: exact hardware packing is assumed everywhere; any wrong word/shift updates the wrong on-card state. `TCB_T_FLAGS_*` is defined twice identically, which suggests copy/paste maintenance debt. Lack of self-contained includes makes standalone reuse brittle.
- Study notes: naming is systematic: `_W` is TCB word index, `_S` shift, `_M` mask, `_V(x)` encoder. This header is small but semantically critical because it directly addresses live connection state.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_values.h`
- Purpose: symbolic value catalog for selected register fields, mostly modal/enum-style hardware values rather than raw addresses or generic bit encoders.
- Important symbols/configuration: SGE mode/value constants (`RXPKTCPLMODE_SPLIT_X`, `INGPADBOUNDARY_*`, `FETCHBURST*`, `HOSTFCMODE_*`, `CIDXFLUSHTHRESH_*`, `RSPD_TYPE_*`), congestion-manager mode values (`CONMCTXT_*`), BAR2 user-doorbell layout (`SGE_UDB_*`), mailbox owner values (`X_MBOWNER_*`), PCIe window shifts, and compressed filter tuple widths/bit subfields (`FT_*`).
- Dependencies: no includes; intended to layer on top of the field definitions in `t4_regs.h` and tuple-related logic elsewhere.
- Integration role: provides the canonical “named value” side of register programming, making caller code use symbolic encodings instead of bare integers.
- Risks: coverage is selective, so callers still need `t4_regs.h` for shifts/masks. Some values are generation-specific (`T6_*`) and easy to mix with older encodings. There is no type checking or validation.
- Study notes: treat this as the semantic companion to `t4_regs.h`: `t4_regs.h` defines where bits live; `t4_values.h` defines which values are meaningful to put there.
