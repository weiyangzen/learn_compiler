# Research: sources/bpf-next/include/linux/t10-pi.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/t10-pi.h`
- Purpose: definitions for T10 Protection Information (DIF/PI) formats and reference-tag helpers used by block integrity code.
- Important symbols: `enum t10_dif_type`, `struct t10_pi_tuple`, `struct crc64_pi_tuple`, helpers `full_pi_ref_tag()`, `t10_pi_ref_tag()`, `ext_pi_ref_tag()`, `lower_48_bits()`, escape constants `T10_PI_APP_ESCAPE`/`REF_ESCAPE`.
- Dependencies: block request/queue state from `blk-mq.h`, endian types, `ilog2`, queue logical block size and integrity interval fields.
- Integration role: converts request position and integrity interval into ref tags matching target formatting rules; shared by integrity-generation/verification code.
- Risks/study notes: ref-tag math depends on logical block size or integrity interval exponent, so queue-limit mismatches will corrupt PI interpretation; `t10_pi_ref_tag()` truncates to 32 bits, while CRC64 tuple paths use 48-bit external tags.
