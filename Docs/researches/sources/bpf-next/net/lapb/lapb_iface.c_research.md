# Research: sources/bpf-next/net/lapb/lapb_iface.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/lapb/lapb_iface.c`
Owns LAPB control-block lifecycle and the public driver API exposed to other kernel code: register/unregister per-`net_device`, parameter get/set, connect/disconnect/data request/receive entrypoints, callback dispatch, and device-notifier reactions. Key symbols are the global `lapb_list`, refcount helpers, `lapb_register/unregister`, `lapb_connect_request`, `lapb_disconnect_request`, `lapb_data_request`, `lapb_data_received`, and `lapb_device_event`; dependencies are `struct lapb_cb` from `net/lapb.h`, timers/queues/locks, and notifier events for `ARPHRD_X25` devices. Integration role is the façade around the LAPB state machine; main risks are lifetime/concurrency complexity (`lapb_unregister` busy-waits on refs, timer shutdown ordering, callbacks invoked under protocol transitions) and the fact that only `init_net` device events are handled.
