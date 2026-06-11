# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dat_v1.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dat_v1.c`
- Purpose: software shadow plus MMIO programming for v1 8-byte DAT entries.
- Important symbols: DAT field macros (`DAT_0_DYNAMIC_ADDRESS`, `DAT_0_STATIC_ADDRESS`, reject bits, parity bit); shadow helpers `hci_dat_w0_write()` / `hci_dat_w1_write()`.
- Core logic: `hci_dat_v1_init()` validates DAT presence/entry size, allocates a shadow array and occupancy bitmap, and clears hardware entries; `alloc_entry()` finds the first zero bit and initializes default reject flags.
- Integration: `set_dynamic_addr()` stores address plus parity encoding; `set_static_addr()`, `set_flags()`, `clear_flags()`, `get_index()`, and `restore()` are used by command prep, IBI setup, and resume.
- Risks/study notes: `get_index()` searches only `DAT_0_DYNAMIC_ADDRESS`, so it is for I3C dynamic-address lookups, not general static/I2C cases; restore writes the full shadow blindly and assumes hardware layout still matches.
