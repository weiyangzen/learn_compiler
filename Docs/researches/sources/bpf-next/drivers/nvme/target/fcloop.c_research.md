# Research: sources/bpf-next/drivers/nvme/target/fcloop.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/fcloop.c`
- Purpose: FC loopback/simulation transport tying host FC and target FC layers together for testing/debugging.
- Important symbols/config:
  - Config/sysfs interface: class `fcloop`, device `ctl`, attributes `add_*`, `del_*`, `set_cmd_drop`.
  - Core simulated entities: `fcloop_lport`, `fcloop_nport`, `fcloop_rport`, `fcloop_tport`, `fcloop_fcpreq`, `fcloop_lsreq`.
  - Templates: host-side `fctemplate`, target-side `tgttemplate`.
  - Fault injection: `drop_opcode`, `drop_instance`, `drop_amount`.
- Dependencies:
  - Host NVMe-FC APIs, target NVMe-FC transport APIs, shared `nvmet_wq`.
- Integration role:
  - Registers synthetic local/remote/target FC ports and forwards LS/FCP traffic between host and target implementations in-kernel.
  - Provides a harness for exercising FC target code without real hardware.
- Risks:
  - State is driven by ad hoc sysfs commands and shared global lists protected by `fcloop_lock`; teardown ordering is delicate.
  - Fault injection can intentionally leave requests dropped, useful for testing but easy to misread during debugging.
  - The looped host/target coupling means both sides’ lifecycle bugs can amplify each other.
- Study notes:
  - Treat this as a test shim, not a production transport.
  - The `*_ls_req`, `*_xmt_ls_rsp`, and `fcloop_fcp_req` paths show how FC target entrypoints are consumed.
