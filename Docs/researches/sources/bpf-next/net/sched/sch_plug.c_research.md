# Research: sources/bpf-next/net/sched/sch_plug.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_plug.c`
- Purpose: implements `plug`, a control-plane qdisc that buffers traffic until explicit netlink release commands.
- Important symbols/config: `struct plug_sched_data`, state fields `unplug_indefinite`, `throttled`, `pkts_current_epoch`, `pkts_last_epoch`, `pkts_to_release`, byte `limit`; actions `TCQ_PLUG_BUFFER`, `TCQ_PLUG_RELEASE_ONE`, `TCQ_PLUG_RELEASE_INDEFINITE`, `TCQ_PLUG_LIMIT`.
- Core flow: enqueue either appends packets or drops above the byte limit; dequeue returns nothing while throttled, otherwise releases either all traffic (`unplug_indefinite`) or the committed packet count.
- Dependencies: only core qdisc/netdevice APIs and `tc_plug_qopt`; no filters, class ops, or timing subsystem.
- Integration role: qdisc id `"plug"` is a simple gate used for explicit output commit/checkpointing workflows.
- Risks: epoch accounting is packet-based while limit is byte-based; incorrect command ordering can leave the queue blocked or release unintended buffered traffic; dequeue side effects depend on external `netif_schedule_queue()` calls from `change()`.
- Study notes: the comments describe the intended protocol; the implementation is correspondingly minimal and state-machine driven.
