# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-hvpipe.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-hvpipe.c`
- Purpose: userspace-facing HVPIPE transport for exchanging messages with hypervisor-managed sources such as HMCs.
- Important symbols/config: `rtas_ibm_receive_hvpipe_msg()`, `rtas_ibm_send_hvpipe_msg()`, `papr_hvpipe_dev_create_handle()`, per-handle read/write/poll/release ops, `hvpipe_event_interrupt()`, `hvpipe_migration_handler()`, `papr_hvpipe_init()`.
- Dependencies: RTAS send/receive-hvpipe functions, RTAS work-area API, event-source IRQs, miscdevice/anon-inode FDs, PAPR sysparm `HVPIPE_ENABLE`, migration hooks from `mobility.c`.
- Integration role: exposes `/dev/papr-hvpipe` plus per-source anonymous FDs; IRQ handler wakes waiting readers or drains unclaimed messages so the single hypervisor pipe does not remain blocked.
- Risks: only one open handle per source ID, global `hvpipe_feature` is used to hard-disable access during migration, and message draining on release/unclaimed events is essential because hypervisor only sends a new event after the old payload is read.
- Study notes: user-visible framing adds `struct papr_hvpipe_hdr` before payload; current implementation only supports HMC sources and effectively only one 4K buffer-list entry per send.
