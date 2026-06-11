# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/queue.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/queue.h`
- Declares the TX queue data structures and public queue API used across the driver.
- `struct cw1200_txpriv` carries firmware-facing metadata per enqueued frame: link IDs, TID, rate ID, and payload offset.
- Integration role: shared by TX/RX, STA, scan direct-probe handling, and queue management logic.
- Study note: `cw1200_queue_get_queue_id()` and `cw1200_queue_get_generation()` expose the packet-ID encoding expected by completion/requeue code.
