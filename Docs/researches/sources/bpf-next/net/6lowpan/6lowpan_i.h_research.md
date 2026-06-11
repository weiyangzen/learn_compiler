# Research: sources/bpf-next/net/6lowpan/6lowpan_i.h

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/net/6lowpan/6lowpan_i.h`
- Purpose: private internal header for the 6LoWPAN core; provides `lowpan_is_ll()` and declares `lowpan_ndisc_ops`, `addrconf_ifid_802154_6lowpan()`, plus debugfs init/exit hooks.
- Integration: all users assume the device is already `ARPHRD_6LOWPAN`; debugfs helpers compile to no-ops when `CONFIG_6LOWPAN_DEBUGFS` is off.
- Risks/study notes: small but central glue header; the inline `lowpan_is_ll()` is the common lltype discriminator used by core/debugfs/IPHC code.
