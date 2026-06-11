# Research: sources/bpf-next/kernel/sched/wait_bit.c

Source group: `group-003936-341bfab8a4c5`
Grouped report: `Docs/researches/groups/group-003936-341bfab8a4c5_research.md`

## `sources/bpf-next/kernel/sched/wait_bit.c`
- Purpose: implements `wait_on_bit*()` and variable-based wait helpers using a shared hashed waitqueue table instead of one waitqueue per bit/variable.
- Important symbols: `WAIT_TABLE_BITS`/`WAIT_TABLE_SIZE`, `bit_waitqueue()`, `wake_bit_function()`, `__wait_on_bit()`, `__wait_on_bit_lock()`, `wake_up_bit()`, `__var_waitqueue()`, `init_wait_var_entry()`, `wake_up_var()`, and the action helpers `bit_wait()`, `bit_wait_io()`, `bit_wait_timeout()`.
- Dependencies/config: uses `sched.h`, atomic bitops (`test_bit`, `test_and_set_bit`, `test_bit_acquire`), `jiffies`, and hash helpers. `DEFINE_WAIT_BIT` and `struct wait_bit_queue_entry` carry the `(word, bit)` identity through the generic waitqueue layer.
- Integration role: provides efficient blocking for “wait until bit clears” and “wait until associated variable changes” patterns used by other kernel subsystems without dedicated queue storage.
- Risks: hashed queues intentionally mix unrelated waiters, so wake callbacks must fully revalidate `(flags pointer, bit number)` before waking. The caller-side barrier contract is critical: updates must be visible before `wake_up_bit()`/`wake_up_var()` runs.
- Study notes: `__wait_on_bit_lock()` is stricter than plain wait: it uses exclusive waiting and `test_and_set_bit()` to acquire the bit once it clears. Variable waits are implemented as a special case with `bit_nr = -1` and a custom wake function.
