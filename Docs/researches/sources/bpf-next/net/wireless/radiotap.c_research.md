# Research: sources/bpf-next/net/wireless/radiotap.c

Source group: `group-004155-5d3a60f28920`
Grouped report: `Docs/researches/groups/group-004155-5d3a60f28920_research.md`

## `sources/bpf-next/net/wireless/radiotap.c`
Purpose: generic radiotap header iterator implementation exported to the rest of the kernel.

Important symbols/configuration:
- `rtap_namespace_sizes[]` and `radiotap_ns`: built-in alignment/size table for standard radiotap fields.
- `ieee80211_radiotap_iterator_init()`: validates header version/length, sets parser state, and skips extended bitmap words.
- `find_ns()`: resolves vendor namespace descriptors against caller-supplied vendor namespace tables.
- `ieee80211_radiotap_iterator_next()`: core iterator; handles present-bit scanning, alignment padding, vendor namespaces, namespace resets, extended bitmaps, and boundary checks.
- Exported functions: `ieee80211_radiotap_iterator_init` and `ieee80211_radiotap_iterator_next`.

Dependencies:
- Uses cfg80211 radiotap iterator structs from public headers and low-level helpers like `get_unaligned_le16/32`.
- No direct dependency on the rest of cfg80211 wireless state; this is a reusable parser utility.

Integration role:
- Supports consumers that need to inspect monitor/radiotap metadata without duplicating parser logic.
- Encodes ABI knowledge of standard radiotap field sizes/alignment and vendor namespace traversal.

Risks:
- Boundary and alignment handling are critical; malformed radiotap input must only yield `-EINVAL`/`-ENOENT`.
- Unknown fields in the standard namespace terminate iteration with `-ENOENT`; unknown vendor namespaces are exposed as raw vendor namespace items instead.
- Pointer math is done with `unsigned long`; correctness depends on careful max-length checks throughout.

Study notes:
- The iterator returns payload pointers that may be unaligned; callers must use unaligned access helpers.
- The special handling for `RADIOTAP_NAMESPACE`, `VENDOR_NAMESPACE`, and `EXT` explains most of the complexity.
