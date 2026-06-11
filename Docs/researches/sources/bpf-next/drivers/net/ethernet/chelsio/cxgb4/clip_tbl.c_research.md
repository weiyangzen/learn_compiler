# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.c

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.c`
- Manages the CLIP table used for address-based offload bookkeeping, especially IPv6 local addresses tied to a physical device. It hashes entries into a software table and issues firmware mailbox commands for IPv6 CLIP allocation/release.
- Core symbols are `cxgb4_clip_get()`, `cxgb4_clip_release()`, `cxgb4_update_root_dev_clip()`, `clip_tbl_show()`, and `t4_init_clip_tbl()/t4_cleanup_clip_tbl()`. Hashing splits the table into IPv4 and IPv6 halves via `ipv4_clip_hash()` and `ipv6_clip_hash()`.
- Dependencies include `netdev2adap()`, `t4_wr_mbox_meat()`, IPv6 address lists via `inet6_dev`, VLAN/master-device traversal, and the `clip_tbl`/`clip_entry` definitions. Risks/study notes: `cxgb4_clip_get()` does not re-check for duplicates after dropping the read lock, and the IPv6 FW-allocation failure path leaves the newly allocated entry linked into the hash/free accounting state before returning an error.
