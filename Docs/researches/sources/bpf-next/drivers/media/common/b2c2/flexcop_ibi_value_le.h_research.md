# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop_ibi_value_le.h

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop_ibi_value_le.h`
- Purpose: little-endian generated register union for the same FlexCop IBI register set.
- Important symbols: same `flexcop_ibi_value` union and named register views as the BE file, but with reversed bitfield ordering suitable for LE architectures.
- Dependencies: selected by `flexcop-reg.h` when `__LITTLE_ENDIAN` is defined.
- Integration role: this is the likely active layout on common x86 systems; all FlexCop register manipulation in this subset depends on these field names.
- Risks: bitfield portability is compiler/ABI-sensitive; many live codepaths assume field names like `Rcv_Data_sig`, `PID_enable_bit`, or `sram_chip` map correctly here.
- Study notes: useful reference when tracing register writes in `flexcop-hw-filter.c`, `flexcop-i2c.c`, and `flexcop-sram.c`.
