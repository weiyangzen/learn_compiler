# Research: sources/bpf-next/lib/dim/net_dim.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dim/net_dim.c`
- Purpose: network-specific DIM policy, profile tables, and IRQ moderation plumbing.
- Important symbols: RX/TX moderation profile tables, `net_dim_get_*_moderation`, `net_dim_init_irq_moder`, `net_dim_free_irq_moder`, `net_dim_setting`, `net_dim`, and internal decision helpers.
- Dependencies/configuration: depends on `<linux/dim.h>`, `<linux/rtnetlink.h>`, RCU, workqueues, and a `struct net_device` field `irq_moder`.
- Integration role: owns the network profile search policy, dynamically chooses profile index based on traffic stats, schedules device-specific work when a new profile should be applied, and manages RCU-published moderation tables per device.
- Risks/study notes: decision logic compares bpms, then ppms, then event rate, so throughput dominates IRQ-rate reduction; lifetime rules matter because profiles are RCU-freed while readers fetch them locklessly.
