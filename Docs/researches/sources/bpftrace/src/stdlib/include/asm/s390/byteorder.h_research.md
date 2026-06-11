# Research: sources/bpftrace/src/stdlib/include/asm/s390/byteorder.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/byteorder.h`
Purpose: declare s390 as big-endian in this header surface. Important symbols: includes `linux/byteorder/big_endian.h`. Integration role: switches generic byte-order helpers/constants to big-endian behavior. Risks/study notes: endianness is hard-coded here, so any mixed-endian scenario is out of scope.
