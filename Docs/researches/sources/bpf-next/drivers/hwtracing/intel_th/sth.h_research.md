# Research: sources/bpf-next/drivers/hwtracing/intel_th/sth.h

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/sth.h`
- STH register offsets and in-memory layout of one software channel aperture.
- Important symbols: `REG_STH_*`, `struct intel_th_channel`.
- Study note: the channel struct layout is part of the MMIO contract used by both direct mmap and `sth_stm_packet()`.
