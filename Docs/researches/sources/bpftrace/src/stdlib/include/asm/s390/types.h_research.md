# Research: sources/bpftrace/src/stdlib/include/asm/s390/types.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/types.h`
Purpose: s390 UAPI scalar/vector type header. Important symbols: includes `asm-generic/int-ll64.h`; defines `addr_t`, `saddr_t`, and packed/aligned(4) `__vector128` with either `{__u64 high, low}` or `__u32 u[4]` views. Integration role: exposes s390-specific address aliases and vector layout needed by ABI-aware code. Risks/study notes: `__vector128` packing/alignment is notable and non-default; consumers relying on 16-byte natural alignment would be wrong here.
