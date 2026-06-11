# Research: sources/bpf-next/include/linux/connector.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/connector.h`
Purpose: kernel connector/netlink message bus API for registering callbacks and sending connector messages.

- Important symbols: queue/device/callback structs (`cn_queue_dev`, `cn_callback_entry`, `cn_dev`), callback registration (`cn_add_callback`, `cn_del_callback`), send APIs (`cn_netlink_send_mult`, `cn_netlink_send`), lower-level queue management helpers.
- Dependencies: netlink/socket stack (`struct sock`, `netlink_skb_parms`), workqueues, lists, refcounting, UAPI connector message definitions.
- Integration role: in-kernel producers/consumers use it to publish or receive connector events over netlink groups.
- Risks: send path may silently fail under memory pressure; group/port routing semantics are nontrivial. Callback lifetime uses both `refcount_t` and queue-level references.
- Study notes: `cn_netlink_send_mult()` is the real general primitive; `cn_netlink_send()` is the simpler variant without a filter hook.
