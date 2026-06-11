# Research: sources/bpf-next/kernel/irq/ipi.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/ipi.c`
Generic IPI reservation/send API: `irq_reserve_ipi()` allocates Linux IRQs from an IPI domain and binds them to a destination cpumask, `irq_destroy_ipi()` frees them, `ipi_get_hwirq()` exposes the underlying hardware ID, and `ipi_send_single()` / `ipi_send_mask()` dispatch through chip `ipi_send_*` callbacks. It distinguishes “single HW irq for all CPUs” from “per-CPU HW irq” domains and records `ipi_offset` in `irq_data.common`. Risks are mostly input validation and domain semantics: destination masks must match the reservation model, especially for per-CPU domains with no holes allowed.
