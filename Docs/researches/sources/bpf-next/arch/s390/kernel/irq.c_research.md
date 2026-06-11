# Research: sources/bpf-next/arch/s390/kernel/irq.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/irq.c`
Purpose: core s390 interrupt dispatch and reporting, covering external/I/O interrupt entry, `/proc/interrupts` display, dynamic IRQ lower bound, external-interrupt handler registration, and IRQ subclass control.

Important symbols/configuration: `irqclass_main_desc` and `irqclass_sub_desc` define `/proc/stat` and `/proc/interrupts` taxonomy; entry points `do_io_irq()` and `do_ext_irq()`; external interrupt hash table `ext_int_hash[32]`; registration API `register_external_irq`/`unregister_external_irq`; subclass refcounting via `irq_subclass_register`.

Dependencies: lowcore interrupt fields (`tpi_info`, external interrupt parms), generic IRQ core (`generic_handle_irq`, `request_irq`, `irq_desc`), async interrupt stack handling (`call_on_stack`, `get_lowcore()->async_stack`), idle accounting hooks from `idle.c`, vtime updates, RCU and spinlocks.

Integration role: arch entry code lands here for ext/I/O interrupts; exports registration hooks used by facilities like measurement alerts; provides user-visible interrupt accounting; enables/disables subclass bits in control register 0.

Risks: interrupt entry logic is stateful around idle (`CIF_ENABLED_WAIT`) and timer/vtime updates; `unregister_external_irq` walks bucket and deletes matching handlers without early exit, so duplicate registrations would all be removed; `irq_pending()` loop for LPAR I/O means behavior differs by virtualization mode.

Study notes: understand `do_io_irq()`/`do_ext_irq()` first, then `do_ext_interrupt()` registration flow; `/proc/interrupts` output is partly synthetic from `irq_stat` per-CPU arrays rather than generic IRQ descriptors.
