# Research: sources/bpf-next/arch/s390/kernel/perf_event.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/perf_event.c`
Purpose: provides s390 arch-specific perf helpers shared across PMUs, especially guest/host context classification, service-level reporting, callchain walking, and PMU sysfs event formatting.

- Guest detection helpers (`sie_block`, `is_in_guest`, `guest_is_user_mode`, `instruction_pointer_guest`) interpret s390/KVM state from `pt_regs` and the SIE exit path.
- `perf_arch_instruction_pointer()` and `perf_arch_misc_flags()` are the key arch hooks used by perf core; the latter has a special fast path for synthetic regs produced by the `cpum_sf` PMU (`int_code == 0x1407` and `CPU_MF_INT_SF_PRA`).
- `perf_event_print_debug()` and `service_level_perf_print()` query CPU Measurement Facility state via `qctri()` and `qsi()` and publish debug/service-level summaries if counter or sampling facilities exist.
- Callchains are implemented with arch unwinders: kernel via `unwind_for_each_frame`, user via `arch_stack_walk_user_common`.
- `cpumf_events_sysfs_show()` is the common sysfs show callback used by PMU event attributes created in other files; it emits `event=0x%04llx`.
- Risks: guest classification depends on specific interrupt/register conventions; the `cpum_sf` special case is intentionally format-coupled to that PMU’s synthetic regs contract.
