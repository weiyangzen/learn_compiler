# Research: sources/bpf-next/include/linux/pstore.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pstore.h`
Purpose: core persistent-storage frontend/backend API for crash logs and related records. Important symbols are `enum pstore_type_id`, `struct pstore_record`, `struct pstore_info`, backend callback contracts (`open/read/write/erase/...`), registration APIs, frontend flag bits, and ftrace CPU/timestamp encoding helpers. Integration spans kmsg dump, filesystems, platform storage backends, and ftrace; risks include ABI stability of record-type IDs, panic-path buffer constraints, and backend responsibility for allocation/record identification.
