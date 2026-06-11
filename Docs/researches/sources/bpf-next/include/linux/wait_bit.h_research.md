# Research: sources/bpf-next/include/linux/wait_bit.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/wait_bit.h`
Builds hashed waitqueues on top of `wait.h` for waiting on individual bits or arbitrary variable addresses. Key types are `wait_bit_key` and `wait_bit_queue_entry`; important APIs/macros are `wait_on_bit*()`, `wait_var_event*()`, `wake_up_bit()`, `wake_up_var()`, `clear_and_wake_up_bit()`, and `store_release_wake_up()`, all with explicit acquire/release ordering commentary. Integration is with lock bits, page flags, and custom state variables; study the synchronization guarantees closely because correctness depends on paired wakeups and ordered loads/stores, not just sleeping behavior.
