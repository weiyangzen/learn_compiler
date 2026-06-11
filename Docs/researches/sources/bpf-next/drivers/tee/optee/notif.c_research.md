# Research: sources/bpf-next/drivers/tee/optee/notif.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/notif.c`
- Purpose/integration: Small notification wait/send primitive used by OP-TEE RPC and async-notification paths; lets secure world block on keys without spinning in secure context.
- Key symbols/risks/study notes: `optee_notif_wait()` uses a per-key completion list plus a posted-bit bitmap for early sends; `optee_notif_send()` wakes a waiter or records the key for later; `optee_notif_init()` sizes the bitmap from negotiated max key. Single-waiter-per-key is enforced (`-EBUSY`), so callers must treat duplicate waits as logic bugs.
