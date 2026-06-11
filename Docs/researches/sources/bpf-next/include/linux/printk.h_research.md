# Research: sources/bpf-next/include/linux/printk.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/printk.h`
Purpose: central public interface for kernel logging, console loglevel control, rate limiting, deferred printing, one-shot logging, debug logging, hex dumps, and optional printk indexing metadata. Important symbols include `_printk`, `printk`, `pr_*` macros, `printk_once`, `printk_ratelimited`, `printk_cpu_sync_get_irqsave`, `struct va_format`, `struct pi_entry`, plus many `CONFIG_PRINTK`, `CONFIG_DYNAMIC_DEBUG`, `CONFIG_PRINTK_INDEX`, and `CONFIG_SMP` stubs/fallbacks. Integration role is cross-cutting across nearly all subsystems; major risks are context sensitivity (deferred printing, CPU sync lock caveats, interrupt rules), behavior changes under config stubs, and hidden compile-time behavior in `pr_fmt()` / printk-index metadata emission.
