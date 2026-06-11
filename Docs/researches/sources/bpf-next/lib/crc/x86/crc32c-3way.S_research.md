# Research: sources/bpf-next/lib/crc/x86/crc32c-3way.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crc/x86/crc32c-3way.S`
Implements `crc32c_x86_3way(u32 crc, const u8 *buffer, size_t len)` for x86_64 using hardware `crc32{b,w,l,q}` plus `pclmulqdq` folding. The flow is: bytewise align to 8 bytes, process three interleaved lanes in 24-byte stripes, fold lane CRCs with `K_table`, then finish tail bytes with non-interleaved CRC instructions; `SMALL_SIZE` and the `128*24` full-block threshold are key tuning constants. Dependencies are x86 CRC/PCLMUL ISA support and Linux symbol macros from `<linux/linkage.h>`. Main risks are architecture specificity, tight coupling to the polynomial constants in `K_table`, and correctness/perf sensitivity around the skipped third-lane final qword and the length/alignment bookkeeping.
