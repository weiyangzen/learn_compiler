# Research: sources/bpf-next/drivers/misc/lkdtm/kstack_erase.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/kstack_erase.c`
- Purpose: validates that task stack bytes below the tracked low watermark are overwritten with `KSTACK_ERASE_POISON`.
- Important symbols/config: `check_stackleak_irqoff()` is `noinstr` and runs with IRQs disabled; depends on `CONFIG_KSTACK_ERASE` or reports `XFAIL` if unsupported/disabled; category exported as `stackleak_crashtypes`.
- Dependencies: `<linux/kstack_erase.h>`, current task stack helpers, alignment helpers, and instrumentation barriers.
- Integration role: single LKDTM crash type for stack erase verification, wired into the global category list in `core.c`.
- Risks: correctness depends on very tight assumptions about instrumentation, fixed stack frame behavior, and no intervening stack use; noisy architectures/toolchains could make this fragile.
- Study notes: it computes `untracked_high` from min(current SP, `current->lowest_stack`), then verifies every aligned word below `poison_high` matches the poison pattern before printing stack usage metrics.
