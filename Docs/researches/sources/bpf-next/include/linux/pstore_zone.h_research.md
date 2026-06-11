# Research: sources/bpf-next/include/linux/pstore_zone.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pstore_zone.h`
Purpose: generic zone-based pstore backend contract. Important items are read/write/erase callback typedefs, `struct pstore_zone_info`, size/alignment expectations, and registration helpers. Integration abstracts storage media behind fixed zones for kmsg/pmsg/console/ftrace; risk is documented semantic meaning of special write errors (`-EBUSY`, `-ENOMSG`) and strict sizing constraints.
