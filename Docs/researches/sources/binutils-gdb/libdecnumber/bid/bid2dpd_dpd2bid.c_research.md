# Research: sources/binutils-gdb/libdecnumber/bid/bid2dpd_dpd2bid.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libdecnumber/bid/bid2dpd_dpd2bid.c`
- Implements BID<->DPD conversion for decimal32/64/128 using manual multiword arithmetic, reciprocal-multiply division tricks, and lookup tables from `bid2dpd_dpd2bid.h`.
- Important machinery: macros `__mul_64x64_to_128`, `__add_128_*`, `__mul_128x128_high`; functions `_bid_to_dpd32/64/128` and `_dpd_to_bid32/64/128`. Integration role is low-level decimal encoding translation; risks/study: correctness depends on exact bitfield/combo-field manipulation and constant-table math, especially for 128-bit paths and special NaN/Inf encodings.
