# Research: sources/bpf-next/drivers/nfc/nfcsim.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcsim.c`
- Purpose: in-kernel NFC digital-device simulator that creates two linked virtual peers.
- Important symbols: `struct nfcsim`, `struct nfcsim_link`, `nfcsim_send()`, `nfcsim_link_recv_skb()`, `nfcsim_digital_ops`, and debugfs `dropframe`.
- Dependencies: NFC digital core (`nfc_digital_allocate_device`), workqueues/delayed work, wait queues, debugfs, and random-byte generation.
- Integration role: models initiator/target exchanges by storing an SKB on one link and waking the peer after a small randomized delay; exports two registered digital devices (`dev0`, `dev1`).
- Risks: mode/rf_tech matching is coarse and failure returns `-EINVAL`, so debugging protocol mismatches depends on callers interpreting errors. Synchronization uses a simple `cond` flag plus wait queue; correctness assumes single outstanding frame semantics. Exit path assumes both devices were created.
- Study notes: only `NFC_PROTO_NFC_DEP_MASK` is registered. `dropframe` is a useful fault-injection knob for exercising retry/timeout paths.
