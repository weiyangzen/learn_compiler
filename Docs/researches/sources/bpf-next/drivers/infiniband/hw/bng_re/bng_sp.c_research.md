# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_sp.c

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_sp.c`
- Purpose: slow-path device attribute discovery for the newer `bng_re` driver. It queries firmware for function capabilities and version, and derives whether PCIe atomic requests are enabled.
- Important symbols: `bng_re_is_atomic_cap()` reads `PCI_EXP_DEVCTL2_ATOMIC_REQ`; `bng_re_query_version()` issues `CMDQ_BASE_OPCODE_QUERY_VERSION`; `bng_re_get_dev_attr()` issues `CMDQ_BASE_OPCODE_QUERY_FUNC`, allocates a DMA side buffer, and fills `struct bng_re_dev_attr`.
- Dependencies: Linux PCI/DMA APIs, `bng_re_rcfw_*` command helpers, firmware response structs from `bng_fw.h`, TLV-aware request accessors via `bng_tlv.h`, and capability helpers like `_is_max_srq_ext_supported()`.
- Integration role: this is the bridge from firmware/HW-reported limits into the driver’s in-memory capability table used by upper layers. It clamps several values to software limits such as `BNG_RE_MAX_OUT_RD_ATOM`, `BNG_VAR_MAX_WQE`, `BNG_VAR_MAX_SGE`, and doubles HW GID count up to `BNG_RE_NUM_GIDS_SUPPORTED`.
- Risks: `fw_ver` is stored as four raw bytes, not a C string; `max_qp_wr`/`max_srq_wr` are decremented by one and assume FW reports at least 1; the TQM allocation byte unpacking is endian-sensitive but explicitly normalizes through `le32_to_cpu()`.
- Study notes: the side-buffer pattern is central here. The primary response object is small, while real capability fields live in `creq_query_func_resp_sb`, DMA-backed and sized in firmware “CMDQE units”.
