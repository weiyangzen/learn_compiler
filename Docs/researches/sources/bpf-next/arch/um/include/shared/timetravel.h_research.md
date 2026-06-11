# Research: sources/bpf-next/arch/um/include/shared/timetravel.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/timetravel.h`
- Purpose: shared time-travel mode definition and reporting helpers.
- Important symbols: `enum time_travel_mode`, `time_travel_mode`, `time_travel_should_print_bc_msg`, `time_travel_print_bc_msg()`.
- Dependencies/integration: imported by delay, IRQ, timer, and vhost-user/virtio paths.
- Risks/study notes: without config support the globals become compile-time constants, so callers should expect modes to be compiled out.
