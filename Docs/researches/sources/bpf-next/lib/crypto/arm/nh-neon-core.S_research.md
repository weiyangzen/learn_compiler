# Research: sources/bpf-next/lib/crypto/arm/nh-neon-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/nh-neon-core.S`
NEON implementation of NH, the almost-universal hash used in Adiantum-style constructions. `nh_neon()` processes message data in 16-byte strides; `_nh_stride` loads message and rotating key windows, adds them wordwise, performs 32x32->64 multiplies, and accumulates four independent pass sums. Dependencies are the NH key/message layout, `NH_NUM_PASSES`, and the wrapper in `nh.h`. Risk is low compared to the bigger arithmetic files; the key study point is the four-pass accumulation strategy and the requirement that `message_len % 16 == 0`.
