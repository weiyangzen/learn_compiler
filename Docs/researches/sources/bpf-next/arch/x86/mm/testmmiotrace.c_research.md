# Research: sources/bpf-next/arch/x86/mm/testmmiotrace.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/testmmiotrace.c`
Purpose: dangerous self-test module for `mmiotrace`, exercising MMIO read/write tracing plus repeated `ioremap()`/`iounmap()` churn.

Important symbols/configuration:
- Module params:
  - `mmio_address` (`module_param_hw(..., iomem, ...)`)
  - `read_far`
- Test helpers:
  - `do_write_test()`
  - `do_read_test()`
  - `do_read_far_test()`
  - `do_test()`
  - `do_test_bulk_ioremapping()`
- Module lifecycle: `init()` and `cleanup()`.

Dependencies:
- MMIO APIs `ioremap/iounmap/ioread*/iowrite*`.
- `mmiotrace_printk()` logging.
- lockdown policy via `security_locked_down(LOCKDOWN_MMIOTRACE)`.

Integration role:
- Optional test module validating mmiotrace behavior and past deferred-free bugs around repeated ioremap reuse.

Risks:
- Intentionally writes “rubbish” into PCI/MMIO space; unsafe unless operator fully controls target region.
- `read_far` can expand mapping size from 16 KiB to 8 MiB.
- No guardrails beyond lockdown and required `mmio_address`.

Study notes:
- Useful mostly as a usage pattern and stress harness, not as a reusable library component.
