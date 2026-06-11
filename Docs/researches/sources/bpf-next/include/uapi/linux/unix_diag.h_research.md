# Research: sources/bpf-next/include/uapi/linux/unix_diag.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/unix_diag.h`
UNIX socket diagnostic netlink ABI. `struct unix_diag_req`, `unix_diag_msg`, `unix_diag_vfs`, `unix_diag_rqlen`, the `UDIAG_SHOW_*` request flags, and the `UNIX_DIAG_*` attribute enum define the message contract. It depends on `<linux/types.h>` and integrates with socket-diag tooling querying AF_UNIX socket metadata. Risks are attribute negotiation/optional field handling and correct interpretation of cookies and show flags.
