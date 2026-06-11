# Research: sources/bpf-next/arch/um/drivers/cow.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/cow.h`
Purpose: public API for UML COW disk header parsing/writing and layout calculations.

Important symbols/configuration: `init_cow_file`, `read_cow_header`, `write_cow_header`, `cow_sizes`, and a generic `file_reader` callback shape.

Dependencies/integration: consumed by `ubd_kern.c` and implemented in `cow_user.c`.

Risks/study notes: the API exposes versioned header parsing and offset outputs separately, which is necessary because older formats differ in bitmap/data alignment rules.
