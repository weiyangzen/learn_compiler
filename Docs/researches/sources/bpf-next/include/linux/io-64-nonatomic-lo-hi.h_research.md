# Research: sources/bpf-next/include/linux/io-64-nonatomic-lo-hi.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io-64-nonatomic-lo-hi.h`
- Purpose: same fallback space as the previous header, but for devices requiring low-32 then high-32 ordering.
- Important symbols/config: `lo_hi_readq{,_relaxed}`, `lo_hi_writeq{,_relaxed}`, iomap-style `ioread64_lo_hi`/`iowrite64_lo_hi`, and big-endian variants; conditional macro exports for `readq`, `writeq`, `ioread64`, `iowrite64`, etc.
- Dependencies/integration/risks/study notes: same dependency pattern as the hi-lo header. The critical integration detail is register ordering: using `lo_hi_*` vs `hi_lo_*` is a device ABI decision. The `_is_nonatomic` markers advertise that callers must tolerate torn reads/writes at the hardware level.
