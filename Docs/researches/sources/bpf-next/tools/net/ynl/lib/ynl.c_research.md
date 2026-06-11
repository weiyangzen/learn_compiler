# Research: sources/bpf-next/tools/net/ynl/lib/ynl.c

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

## `sources/bpf-next/tools/net/ynl/lib/ynl.c`
- Purpose: C runtime for YNL sockets and message exchange. It builds/sends netlink/genetlink requests, parses replies/ACKs/dumps/notifications, validates response attributes against generated policy tables, and turns kernel extack metadata into readable errors.
- Important symbols:
  - Error helpers/macros: `__yerr_*`, `yerr()`, `perr()`, `ynl_err_reset()`.
  - Extack path reporting: `ynl_err_walk*()`, `ynl_ext_ack_check()`.
  - Message lifecycle: `ynl_msg_start()`, `ynl_msg_end()`, `ynl_gemsg_start*()`.
  - Reply parsing: `__ynl_sock_read_msgs()`, `ynl_cb_error()`, `ynl_cb_done()`, `ynl_check_alien()`.
  - Request execution: `ynl_exec()`, `ynl_exec_dump()`.
  - Socket/family setup: `ynl_sock_create()`, `ynl_sock_read_family()`, `ynl_get_family_info_*()`.
  - Notification queueing: `ynl_ntf_parse()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`.
- Dependencies: relies on Linux netlink/genetlink headers and many helpers/types from `ynl.h` / `ynl-priv.h` such as attribute iterators, policy structs, parse callback codes, generated notification tables, and buffer constants.
- Integration role: this is the shared low-level engine that generated family-specific C bindings plug into via `struct ynl_family`, parse callbacks, policy tables, notification alloc/free hooks, and request state structs.
- Risks:
  - `ynl_get_family_info_cb()` initializes `found_id` to `true`, so the “Family ID missing” branch is effectively unreachable; that looks like a logic bug.
  - `#define NLMSGERR_ATTR_MAX (NLMSGERR_ATTR_MAX + 2)` depends on macro replacement order to extend older kernel extack enums; it is clever but brittle to read/maintain.
  - `ynl_exec_dump()` returns `-1` on parse failure after partially building a list and still terminates it with `YNL_LIST_END`; callers need to treat nonzero return as authoritative.
- Study notes: the key design pattern is “generated metadata drives generic runtime.” Request-side `ys->req_policy` and response-side `rsp_policy` let one generic implementation validate, decode extack offsets, and parse async notifications without hardcoding per-family logic.
