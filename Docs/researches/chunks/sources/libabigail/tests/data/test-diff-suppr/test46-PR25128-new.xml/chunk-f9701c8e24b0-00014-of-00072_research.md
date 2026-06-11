## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial view of a large libabigail ABI XML fixture. This chunk records ABI IR for an Android common-mainline kernel build, including declarations from scheduler, locking, power-management, printk, and IRQ descriptor code. The filename and directory indicate it is the “new” ABI side for a `test-diff-suppr` regression case.

**Important symbols/configuration:**
- XML uses libabigail-style elements: `abi-instr`, `class-decl`, `union-decl`, `enum-decl`, `typedef-decl`, `pointer-type-def`, `array-type-def`, `var-decl`, `function-decl`, and `function-type`.
- Each `abi-instr` groups ABI declarations by original compilation path, e.g.:
  - `kernel/sched/core.c`, `fair.c`, `wait.c`, `wait_bit.c`, `swait.c`, `completion.c`, `cpufreq.c`, `isolation.c`
  - `kernel/locking/mutex.c`, `semaphore.c`, `rwsem.c`, `percpu-rwsem.c`, `spinlock.c`, `qspinlock.c`, `rtmutex.c`, `qrwlock.c`
  - `kernel/power/qos.c`, `main.c`, `suspend.c`, `energy_model.c`
  - `kernel/printk/printk.c`
  - starts `kernel/irq/irqdesc.c`
- ABI-sensitive struct layouts include exact `size-in-bits` and `layout-offset-in-bits`, notably `rq`, `root_domain`, `sched_domain`, `cpuidle_*`, `ww_mutex`, `semaphore`, `rt_mutex`, `console`, `kmsg_dumper`, and `irq_desc`.
- Exported/global ELF symbols are represented with `elf-symbol-id`, including `schedule`, `wake_up_process`, `mutex_lock`, `_raw_spin_lock`, `printk`, `pm_suspend`, `complete`, waitqueue helpers, and many others.

**Dependencies:** The XML depends on a type-id graph where many declarations reference earlier or external `type-id-*` nodes not visible in this chunk. It also encodes source-level dependencies on Android kernel headers such as `include/linux/sched/topology.h`, `include/linux/cpuidle.h`, `include/linux/wait.h`, `include/linux/mutex.h`, `include/linux/console.h`, and `include/linux/irqdesc.h`.

**Integration role:** This file is test data consumed by libabigail’s ABI diff/suppression tests. The “new” suffix implies it is compared against an older ABI XML to validate how ABI changes, suppressions, anonymous types, kernel structs, and exported symbols are handled.

**Risks:**
- This is generated ABI data; manual edits can easily break type-id references, offsets, or test expectations.
- The chunk is partial: it begins mid-declaration and ends inside `irq_desc`, so referenced types and closing XML structure are unavailable here.
- Anonymous structs/unions, bitfield-like offsets, flexible/infinite arrays, and architecture-specific `va_list` layout are especially fragile for ABI comparison.
- Struct layout changes in kernel internals may be intentional but still appear as ABI differences if exported or reachable.

**Study notes:** Read this as ABI IR, not handwritten source. Track declarations by `abi-instr path`, then follow `type-id` references to understand exported function signatures and reachable type layouts. For suppression-test work, focus on whether changed symbols/types are expected to be ignored or reported, especially large scheduler and locking structs whose offsets dominate ABI diffs.
