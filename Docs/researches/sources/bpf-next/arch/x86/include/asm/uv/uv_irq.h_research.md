# Research: sources/bpf-next/arch/x86/include/asm/uv/uv_irq.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uv/uv_irq.h`
Purpose: UV-specific IRQ routing definitions and setup/teardown declarations.

Important symbols/configuration: defines `struct uv_IO_APIC_route_entry` bitfields matching a route entry layout and an affinity selector enum (`UV_AFFINITY_ALL`, `UV_AFFINITY_NODE`, `UV_AFFINITY_CPU`). Declares `uv_setup_irq()` and `uv_teardown_irq()`.

Dependencies/integration: ties UV platform code to IO-APIC style interrupt routing and UV interrupt management code elsewhere.

Risks/study notes: bitfield layouts are notoriously ABI/compiler-sensitive, though this kind of hardware-facing definition is common in kernel arch code. The comment suggests this struct exists only until/unless a generic equivalent is used.
