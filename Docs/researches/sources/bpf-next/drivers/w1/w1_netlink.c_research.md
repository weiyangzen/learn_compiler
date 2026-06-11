# Research: sources/bpf-next/drivers/w1/w1_netlink.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/w1/w1_netlink.c`
- Purpose: connector/netlink transport for the 1-Wire (`w1`) subsystem. It accepts userspace `cn_msg` requests, resolves masters/slaves, queues async work onto per-master threads, and emits replies/notifications.
- Important symbols: `struct w1_cb_block` is the central request/reply arena with refcounted lifetime and reply buffering state; `struct w1_cb_node` binds one async work item to a copied request message, target master/slave, and shared reply block.
- Reply path: `w1_reply_len`, `w1_reply_make_space`, `w1_netlink_setup_msg`, `w1_netlink_queue_cmd`, and `w1_netlink_queue_status` implement packet bundling/splitting. `W1_CN_BUNDLE` controls whether replies are aggregated or sent early.
- Command handling: `w1_process_command_master`, `w1_process_command_slave`, `w1_process_command_io`, and `w1_process_command_addremove` dispatch reads/writes/touch/reset/search/list/add/remove. `w1_get_slaves` either walks `dev->slist` or runs search callbacks that both update kernel state and append discovered ROM IDs.
- Dependencies/integration: depends on connector (`cn_add_callback`, `cn_netlink_send[_mult]`), internal w1 locking/data structures (`w1_masters`, `w1_search_master_id`, `w1_search_slave`, `w1_slave_found`, `w1_attach_slave_device`, bus/list mutexes), and async master threads (`dev->async_list`, `wake_up_process(dev->thread)`).
- Risks: heavy pointer arithmetic over packed variable-length messages; malformed lengths are checked, but correctness depends on many manual bounds calculations. `dev->priv` is temporarily used as per-request scratch state during async processing, so correctness depends on `bus_mutex` exclusion. Error/status encoding uses `(u8)-error`, so protocol consumers must understand errno folding into one byte.
- Study notes: the allocation strategy is worth tracing carefully: original request is copied into `block->request_cn`, `node->msg` points into that copy, and replies are built after the node array. `w1_cn_callback` has two phases: pre-scan to size allocations, then dispatch or immediate error reply.
