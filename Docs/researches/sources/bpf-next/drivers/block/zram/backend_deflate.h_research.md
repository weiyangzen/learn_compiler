# Research: sources/bpf-next/drivers/block/zram/backend_deflate.h

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/backend_deflate.h`
Purpose: header declaring the deflate backend for zcomp registry use. Important symbol: `backend_deflate`. Integration role: consumed by `zcomp.c`; otherwise just couples this backend to the shared `zcomp.h` interface.

Risks/study notes: trivial wrapper; changes only matter if the backend name or ops signature changes.
