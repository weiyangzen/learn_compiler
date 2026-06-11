# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_cpt.c

Source group: `group-002537-b1880802e9fd`
Grouped report: `Docs/researches/groups/group-002537-b1880802e9fd_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_cpt.c`

- Purpose: AF-side control path for the CPT block. It wires CPT interrupts, mailbox handlers, LF allocation/free/reset, inline IPsec enablement, privileged register access, status queries, RXC/context-cache handling, and CPT init-time capability setup.
- Important symbols/config:
  - PCI IDs `PCI_DEVID_OTX2_CPT_PF` / `PCI_DEVID_OTX2_CPT10K_PF` identify the CPT PF during AF probe.
  - `cpt_max_engines_get()`, `cpt_10k_flt_nvecs_get()` size engine fault interrupt handling from `CPT_AF_CONSTANTS1`.
  - Interrupt path is split between OTX2 and newer CN10K-style devices: `cpt_register_interrupts()` / `cpt_10k_register_interrupts()` and matching unregister helpers.
  - Mailbox entry points are the `rvu_mbox_handler_cpt_*` functions; they enforce PF/VF ownership, map per-PF/VF local slots to global CPT LFs, and program `CPT_AF_LFX_*` registers.
  - RXC/context handling is gated by `hw->cap.cpt_rxc`; `rvu_cpt_ctx_flush()` and `cpt_rxc_teardown()` are only relevant on newer silicon paths.
- Dependencies:
  - Heavy reliance on shared RVU infrastructure: `rvu_read64/write64`, `rvu_get_lf`, `rvu_get_blkaddr_from_slot`, PF/VF mapping helpers, BAR2 alias selection, mailbox transport, and NIX/SSO block validation.
  - Cross-block coupling exists for inline IPsec: CPT LF state is validated against NIX and SSO PF_FUNC mappings, and inbound context flush uses a CPT instruction sent via AF->PF mailbox plus NIX CPT credit programming.
- Integration role:
  - This file is the AF authority for CPT hardware ownership and safe exposure to PF/VFs.
  - It is also the bridge between CPT and the rest of the packet pipeline: NIX LF associations, SSO LF associations, inline IPsec direction control, and queue teardown before LF reset/free.
- Risks:
  - `cpt_inline_inb_lf_cmd_send()` records several failures/timeouts in `rc` but always returns `0`; callers can treat failed drain/flush as success.
  - `get_ctx_pc()` appears to populate `ctx_wback_*` and `ctx_psh_*` from the `FFETCH` registers, which looks suspiciously copy-pasted and may report wrong counters.
  - Multiple teardown/poll loops use fixed microsecond-level hard timeouts and only warn on expiry, so AF state can continue after partial hardware quiesce.
  - `validate_and_update_reg_offset()` is the only guard for PF/VF register reads/writes; mistakes there would expose privileged CPT state.
- Study notes:
  - Read this file in three passes: interrupt model, mailbox API surface, then teardown/flush path.
  - Track OTX2 vs non-OTX2 branches carefully; many semantics change only on CN10K-class parts.
  - The LF lifecycle is: allocation/programming -> optional inline IPsec config -> teardown/reset/free, with context flush/RXC drain as special cleanup for inbound paths.
