# Research: sources/bpf-next/drivers/usb/host/ehci-q.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-q.c`
- Purpose/key symbols: Core async/control-bulk-interrupt queue engine: QTD construction (`qtd_fill`, `qh_urb_transaction`), QH creation/update (`qh_make`, `qh_update`, `qh_refresh`), completion/error handling (`qtd_copy_status`, `qh_completions`, `ehci_urb_done`), async linking/unlinking (`qh_link_async`, `start_unlink_async`, IAA-cycle handling), and interrupt test-mode support. This is where toggle rules, TT-buffer clearing, short-read handling, and silicon-quirk recovery are encoded.
- Dependencies/integration/risks: Depends heavily on `ehci.h` data structures/macros, USB core endpoint/URB APIs, hrtimer-based unlink machinery from `ehci-timer.c`, and periodic scheduling hooks from `ehci-sched.c`. Highest-risk study area: lock/order interactions around overlay state, active/unlinked QHs, TT clearing, and dummy-QTD swapping are subtle and correctness-critical.
