# Research: sources/bpf-next/arch/riscv/kernel/sbi.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/sbi.c`
Main SBI layer: version probing, extension discovery, wrapper selection for timer/IPI/RFENCE, debug console support, firmware feature setting (FWFT), remote fence helpers, and poweroff/reboot integration.

The file keeps function pointers `__sbi_set_timer`, `__sbi_send_ipi`, and `__sbi_rfence`, switching them at boot between v0.1 and v0.2+ implementations in `sbi_init()`. v0.1 uses hart masks packed into `unsigned long`, explicitly warning that hart IDs above `BITS_PER_LONG` are not supported. v0.2 RFENCE code batches contiguous hart ranges into `(hbase,hmask)` tuples via `__sbi_rfence_v02()`. System reset support comes from `SBI_EXT_SRST`; debug console from `SBI_EXT_DBCN`; FWFT support from `SBI_EXT_FWFT`.

Integration role is foundational: timers, SMP IPIs, TLB shootdown, suspend, reboot, console, and feature negotiation all build on it. Risks include version-dependent behavior, hartmask limitations under v0.1, and physical-address assumptions in debug-console read/write, which clip requests to a single page.
