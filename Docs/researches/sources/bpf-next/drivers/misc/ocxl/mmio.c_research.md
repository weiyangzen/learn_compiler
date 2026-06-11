# Research: sources/bpf-next/drivers/misc/ocxl/mmio.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/mmio.c`
- Purpose: exported helpers for AFU global MMIO reads/writes with endian handling and simple bit set/clear operations.
- Important symbols: `ocxl_global_mmio_{read,write,set,clear}{32,64}`; `enum ocxl_endian`; bounds check against `afu->config.global_mmio_size`.
- Dependencies: `struct ocxl_afu` from `ocxl_internal.h`; arch MMIO helpers `readl/readq/readl_be/readq_be` etc.
- Integration role: shared API for OCXL clients to access AFU global MMIO safely without open-coding endianness logic.
- Risks: `ocxl_global_mmio_clear64()` performs an unconditional trailing `writeq(tmp, ...)` after the endian-specific switch, which duplicates the write and is wrong for big-endian mode. Helpers do plain read-modify-write without locking; callers must serialize if registers are shared.
- Study notes: host-endian normalization is compile-time sensitive (`__BIG_ENDIAN__`). Compare `set64/clear64` carefully; `clear64` stands out as likely buggy.
