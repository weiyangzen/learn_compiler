# Research: sources/bpf-next/net/ethtool/bitset.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/bitset.c`
Purpose: shared encoder/decoder for ethtool netlink bitset attributes, supporting both compact `(value,mask)` form and verbose named-bit form, for both `u32[]` and `unsigned long[]` bitmaps. Important symbols: `ethnl_bitset32_size()`, `ethnl_put_bitset32()`, `ethnl_update_bitset32()`, `ethnl_parse_bitset()`, plus endian/layout wrappers selected by `BITS_PER_LONG` and `__BIG_ENDIAN`. Dependencies/integration: depends on netlink attribute parsing/policies, `bitmap_{to,from}_arr32()`, ethtool string-name arrays, and is reused by handlers such as debug, features, EEE, and FEC. Risks/study notes: validation is strict and populates `extack` errors for user-visible diagnostics; verbose parsing cross-checks bit index vs. name; the `ethnl_bitmap32_not_zero()` implementation is worth auditing closely because its return logic appears counterintuitive relative to its comment and its use in out-of-range modification checks.
