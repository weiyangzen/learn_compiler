# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/ud.c

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ud.c`
- Purpose: implements unreliable datagram send/receive support, including loopback delivery, 9B/16B header construction, management-packet special cases, permissive-LID handling, and CNP generation helpers.
- Important symbols/configuration: `hfi1_make_ud_req_tbl[]` dispatches by header type; `ud_loopback()` injects same-HFI UD traffic directly into the receive path; `hfi1_make_ud_req_9B()` and `_16B()` build LRH/BTH/DETH or FM management headers; `hfi1_lookup_pkey_idx()`, `opa_smp_check()`, `return_cnp()` and `return_cnp_16B()` implement control-plane rules.
- Dependencies: `hfi.h`, `mad.h`, `verbs_txreq.h`, `trace_ibhdrs.h`, `qp.h`, GRH/AH helpers, pkey/qkey validators, send-context allocation, and receive CQ helpers.
- Integration role: this is the UD-specific half of the verbs transport; `verbs.c` calls `hfi1_make_ud_req()` on send and `hfi1_ud_rcv()` on receive after opcode/QP dispatch.
- Risks/study notes: loopback temporarily drops `s_lock`, calls into receive processing, then reacquires it; correctness depends on the saved `ps->flags` and send ordering checks around pending SDMA. The 16B path mutates GRH-related addressing for OPA-vs-IB GID compatibility, which is subtle and worth tracing alongside actual packet formats.
