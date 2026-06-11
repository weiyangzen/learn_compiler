# Research: sources/bpf-next/net/ethtool/bitset.h

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/bitset.h`
Purpose: public local interface for the ethtool bitset helpers. Important symbols/configuration: `ETHNL_MAX_BITSET_SIZE` is capped at `S16_MAX`; `ethnl_string_array_t` models fixed-width `ETH_GSTRING_LEN` name tables; prototypes expose compactness detection, size estimation, emission, in-place update, and parse-to-`(val,mask)` conversion for both `u32` and `unsigned long` backing stores. Integration role: central contract used by many ethtool netlink handlers to keep bitset marshalling uniform. Study note: callers must choose the `32` vs non-`32` APIs based on bitmap storage layout, not semantic bit width.
