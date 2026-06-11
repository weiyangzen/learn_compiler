# Research: sources/bpf-next/drivers/dma/ioat/hw.h

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/ioat/hw.h`
- Purpose: hardware ABI header for Intel I/OAT descriptor formats and PCI device IDs.
- Important symbols/configuration: version constants `IOAT_VER_*`; descriptor structs for copy/XOR/PQ/PQ16 and super-extended descriptors; opcode fields such as `IOAT_OP_COPY`, `IOAT_OP_XOR`, `IOAT_OP_PQ_VAL_16S`; fixed descriptor size `IOAT_DESC_SZ`.
- Dependencies/integration/risk/study notes: consumed directly by `prep.c` and `dma.c` for raw descriptor programming and error decoding; integration is ABI-sensitive because bitfields/packing define what hardware fetches; risk is highest around extended and super-extended RAID descriptors where layout mistakes become silent hardware failures.
