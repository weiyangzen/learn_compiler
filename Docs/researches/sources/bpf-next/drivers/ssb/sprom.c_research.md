# Research: sources/bpf-next/drivers/ssb/sprom.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/ssb/sprom.c`
Shared SPROM support: converts SPROM words to/from strict hex dumps, implements generic sysfs show/store handlers, freezes/thaws SSB devices around writes, and provides a single architecture-registered PCI fallback SPROM callback. Key entry points are `ssb_attr_sprom_show()`, `ssb_attr_sprom_store()`, `ssb_arch_register_fallback_sprom()`, `ssb_fill_sprom_with_fallback()`, and `ssb_is_sprom_available()`. Risks/study notes: the text format is exact-length and endian-swapped with `swab16()`, fallback SPROM is explicitly PCI-only, and SPROM availability on PCI is gated by ChipCommon revision/capability bits.
