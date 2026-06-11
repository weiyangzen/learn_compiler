# Research: sources/bpf-next/drivers/android/binder/transaction.rs

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder/transaction.rs`
- **Purpose:** Rust representation of a binder transaction as a deliverable work item, plus submission, reply construction, fd translation prep, and on-delivery userspace marshaling.
- **Important symbols/config:** `TransactionInfo`, `TRANSACTION_LAYOUT` (`rb_transaction_layout` offsets ABI), `Transaction`, `new()`, `new_reply()`, `submit()`, `can_replace()`, `prepare_file_list()`, `DeliverToRead` impl.
- **Dependencies:** `Thread`, `Process`, `Node/NodeRef`, allocation/fd translation code, binder defs/errors, kernel time/sync primitives.
- **Integration role:** Sits between thread command parsing and destination delivery. It owns the copied target allocation, tracks reply stack ancestry via `from_parent`, and emits `BR_TRANSACTION`, `BR_TRANSACTION_SEC_CTX`, or `BR_REPLY`.
- **Risks:** Outstanding transaction accounting (`is_outstanding`) must stay balanced across normal delivery, cancellation, and drop paths. Reply/unreply transitions and process freeze behavior are easy regression points.
- **Study notes:** `submit()` shows routing policy: oneway goes via node/process async queues; synchronous calls may target an existing thread in the transaction stack. `do_work()` is the userspace ABI writeout point.
