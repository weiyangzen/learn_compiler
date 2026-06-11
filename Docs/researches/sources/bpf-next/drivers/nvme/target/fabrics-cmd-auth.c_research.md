# Research: sources/bpf-next/drivers/nvme/target/fabrics-cmd-auth.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/fabrics-cmd-auth.c`
- Purpose: handles NVMe-oF DH-HMAC-CHAP authentication send/receive capsules.
- Important symbols/config:
  - Queue auth state: `authenticated`, `dhchap_step`, `dhchap_tid`, challenge/sequence fields, expiry work.
  - Main handlers: `nvmet_execute_auth_send`, `nvmet_execute_auth_receive`.
  - Protocol helpers: `nvmet_auth_negotiate`, `nvmet_auth_reply`, `nvmet_auth_challenge`, `nvmet_auth_success1`, `nvmet_auth_failure1`.
- Dependencies:
  - `linux/nvme-auth.h`, crypto KPP/HMAC support, optional `CONFIG_NVME_TARGET_TCP_TLS` for secure concatenation / PSK insertion, control-plane auth helpers from `nvmet.h`.
- Integration role:
  - Exposed by `fabrics-cmd.c` as fabrics admin/I/O capsule types.
  - Mutates per-queue auth state and can escalate failures to `nvmet_ctrl_fatal_error`.
- Risks:
  - Stateful multi-message protocol with timeout-driven reset; races or partial cleanup can leave queues in awkward auth states.
  - Behavior changes materially with TLS support and configured DH/hash capabilities.
  - Auth failures can delete or poison controller usability, so error paths matter as much as success paths.
- Study notes:
  - Read as a message-state machine keyed by `req->sq->dhchap_step`.
  - `auth_send` consumes host payload and advances state; `auth_receive` synthesizes the next protocol message.
