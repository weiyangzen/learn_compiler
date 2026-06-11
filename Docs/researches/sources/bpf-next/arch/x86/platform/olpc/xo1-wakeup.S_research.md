# Research: sources/bpf-next/arch/x86/platform/olpc/xo1-wakeup.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/olpc/xo1-wakeup.S`
Assembly suspend/resume trampoline for XO-1 STR: saves GDT/IDT/LDT/control/context registers, calls `xo1_do_sleep`, and reconstructs CPU state after OFW returns to `wakeup_start`. It integrates tightly with `save_processor_state()`/`restore_processor_state()` from x86 power code and the PM path in `olpc-xo1-pm.c`. Risk is architectural brittleness: no abstraction layer, exact register/control-register sequencing matters.
