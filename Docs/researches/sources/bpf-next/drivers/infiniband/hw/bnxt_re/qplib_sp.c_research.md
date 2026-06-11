# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_sp.c

Source group: `group-001974-7a1632984b87`
Grouped report: `Docs/researches/groups/group-001974-7a1632984b87_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_sp.c`

- Purpose: slow-path firmware operations for the RoCE driver. This file packages command messages, allocates side buffers, translates host state into firmware request formats, and updates software shadow state after responses.
- Important symbols/configuration:
  - Device/firmware discovery: `bnxt_qplib_query_version()`, `bnxt_qplib_get_dev_attr()`, `bnxt_qplib_is_atomic_cap()`, `bnxt_qplib_set_func_resources()`.
  - SGID management: `bnxt_qplib_get_sgid()`, `bnxt_qplib_add_sgid()`, `bnxt_qplib_del_sgid()`, plus `bnxt_qplib_gid_zero`.
  - Address handles: `bnxt_qplib_create_ah()`, `bnxt_qplib_destroy_ah()`.
  - MR/MW lifecycle: `bnxt_qplib_alloc_mrw()`, `bnxt_qplib_free_mrw()`, `bnxt_qplib_reg_mr()`, `bnxt_qplib_dereg_mrw()`, FRPL alloc/free.
  - Statistics/context reads: `bnxt_qplib_get_roce_stats()`, `bnxt_qplib_qext_stat()`, `bnxt_qplib_read_context()`.
  - Congestion control: `bnxt_qplib_modify_cc()`, `bnxt_qplib_query_cc_param()`, `bnxt_qplib_fill_cc_gen1()`, `bnxt_qplib_read_cc_gen1()`.
  - RoCE mirror flow control: `bnxt_qplib_create_flow()`, `bnxt_qplib_destroy_flow()`.
- Dependencies: depends heavily on `roce_hsi.h` for command/response structs and bit definitions, `qplib_rcfw.h` for transport helpers such as `bnxt_qplib_rcfw_cmd_prep()`, `bnxt_qplib_fill_cmdqmsg()`, `bnxt_qplib_rcfw_send_message()`, and `qplib_tlv.h` for TLV-wrapped congestion-control commands on P5/P7 chips. Also uses DMA-coherent allocations and PCI capability reads from the kernel.
- Integration role: this is the control-plane bridge between software objects (`bnxt_qplib_res`, `bnxt_qplib_mrw`, `bnxt_qplib_ah`, SGID tables) and firmware-managed hardware state. Data initialized here feeds fast-path code indirectly via IDs, page tables, limits, and doorbell metadata.
- Risks:
  - SGID add/delete paths explicitly note missing locking; `active`, `hw_id`, and table contents can race unless serialized by callers.
  - Many request fields are packed manually with endian conversion and bit overlays; small HSI misunderstandings would silently break firmware commands.
  - MR registration/free paths must keep software HWQ allocations consistent with firmware key state; partial-failure handling is present but easy to regress.
  - `get_roce_stats()` maintains `oos_prev` state in `rcfw`; consumers need to understand that `res_oos_drop_count` is reported as a delta, not a raw counter.
  - TLV congestion-control handling is generation-specific and conditional on chip detection, so feature behavior differs materially across hardware families.
- Study notes: the dominant pattern is “prepare base request, optionally allocate DMA side buffer, send via RCFW, decode LE fields, then update shadow software state.” When reading other slow-path files, look for the same transport idiom.
