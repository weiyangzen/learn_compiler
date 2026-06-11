# Research: sources/bpf-next/net/802/garp.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/garp.c`
- Purpose: implementation of IEEE 802.1D Generic Attribute Registration Protocol state machine and PDU handling.
- Important symbols: large `garp_applicant_state_table`, attribute RB-tree helpers, PDU builders/parsers, exported lifecycle/API functions `garp_request_join/leave()`, `garp_init/uninit_applicant()`, `garp_register/unregister_application()`.
- Dependencies: LLC/STP infrastructure, multicast list management, timers, RB trees, RCU, `struct garp_application` ABI from `<net/garp.h>`.
- Integration role: each application instance attaches to a netdevice port, keeps applicant state per attribute, periodically transmits PDUs, receives GARP PDUs through STP demux, and backs VLAN GVRP.
- Risks: parser code is subtle; `dlen = sizeof(*ga) - ga->len` in `garp_pdu_parse_attr()` looks suspicious because length subtraction direction is inverted relative to expected payload-length extraction. Most operations assume valid `dev->garp_port`/applicant pointers from callers. Timer and RCU shutdown ordering matters.
- Study notes: pending messages are batched in `app->pdu`, then converted into LLC UI frames targeting `app->app->proto.group_address`.
